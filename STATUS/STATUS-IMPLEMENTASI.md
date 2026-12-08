# Status Implementasi VieUnicorn 26

**Tanggal audit dokumentasi:** 8 Desember 2026  
**Sumber utama:** repositori publik bahasaunicorn/unicorn, cabang main.

## 1. Nomor versi dan baseline

Pada source CLI yang diaudit, konstanta versi menyatakan:

**26.0.0-bootstrap.27 (B27)**

Dokumen migrasi dalam source juga mencatat checkpoint kerja **B28**. Native CFIR Runner memiliki README sendiri yang menyebut **v5**. Ketiga label tersebut mengacu pada komponen/riwayat yang berbeda dan tidak boleh digabung menjadi satu nomor versi.

## 2. Komponen yang teridentifikasi

| Komponen | Status pada snapshot |
|---|---|
| CLI Go compiler/VM | Ada pada source B27 |
| Lexer/parser produksi | Ada pada frontend Go |
| Semantic analyzer produksi | Ada pada frontend Go |
| Loader sumber dan impor | Ada pada bootstrap Go |
| Artefak produksi .uobj | Ada pada jalur Go |
| Runtime produksi | Ada pada jalur Go |
| Backend ELF Linux x86-64/ARM64 | Ada, terbatas pada cetak teks literal |
| Lexer/parser/semantic seed | Ada dalam VieUnicorn dengan cakupan bertahap |
| .uir seed IR | Ada pada pipeline seed |
| VIR-0 dan verifier | Ada pada pipeline seed |
| CFG-0 | Ada pada pipeline seed |
| CFIR-0/1 dan function runtime | Ada pada pipeline seed |
| Object dan array seed | Ada pada checkpoint B25–B27 |
| .ucfir artifact writer/reader | Dicatat pada checkpoint B28 |
| Native CFIR Runner C11 | Ada sebagai runner mandiri |
| Native Host ABI C11 | Ada sebagai adapter mandiri |
| Compiler self-hosting | Belum tercapai |
| Backend native seluruh bahasa | Belum tercapai |
| unicorn.vie dependency resolver penuh | Belum dibuktikan oleh CLI B27 |

## 3. Status katalog pustaka

Manifest source mencatat 441 modul:

- 22 **runtime-partial**;
- 419 **catalogued-pending**.

Modul parsial tidak berarti seluruh API dalam modul sudah tersedia. Modul pending harus ditolak oleh loader ketika belum dipindahkan ke runtime.

## 4. Status native

Ada dua komponen yang perlu dibedakan:

1. Emitter ELF pada perintah **build-native**, yang hanya menerima pernyataan cetak teks literal tanpa impor.
2. Native CFIR Runner C11 mandiri, yang menjalankan subset artefak **.ucfir** sesuai kontrak runner.

Keduanya tidak berarti seluruh source VieUnicorn dapat dikompilasi menjadi executable native umum.

## 5. Status platform

Registry target bootstrap mencakup Linux, Android, Windows, macOS, BSD, dan WebAssembly. Status **cross-built** berarti binary pernah dibuat; bukan bukti bahwa binary telah dijalankan di perangkat fisik tujuan.

## 6. Status validasi

Dokumen sumber mencatat hasil pengujian host untuk beberapa checkpoint bootstrap, termasuk total suite B27 yang dilaporkan **314/314**. Angka historis tersebut bukan hasil pengujian ulang oleh repositori dokumentasi ini. Jalankan kembali pengujian yang relevan terhadap commit dan toolchain yang dipakai.

## 7. Hal yang masih terbuka

- Memindahkan seluruh compiler produksi dari Go ke VieUnicorn.
- Menyelesaikan semantic analyzer dan sistem tipe seed.
- Menghubungkan compiler seed ke artefak dan runtime produksi.
- Menyelesaikan impor standar dan loader pada jalur seed.
- Menghubungkan Host ABI native ke VM yang benar.
- Memperluas CFIR dan runner tanpa menyimpang dari semantik bahasa.
- Menyediakan backend native umum dan ABI/linker yang tepat.
- Memvalidasi binary Android dan target lain pada perangkat fisik.
- Mem-port seluruh katalog pustaka.
- Menyelesaikan parser manifest dan orkestrasi paket.
- Memperluas tes fuzzing, Unicode, quoting, keamanan, dan integrasi.

## 8. Aturan membaca status

Semua klaim status harus menyebut versi, commit, target, dan bukti. Status satu komponen tidak boleh digunakan sebagai bukti bahwa seluruh ekosistem sudah selesai.
