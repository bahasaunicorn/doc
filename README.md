# Dokumentasi VieUnicorn 26

**Bahasa pemrograman:** VieUnicorn 26  
**Pencipta dan pengembang:** Rasya  
**Pemelihara dokumentasi:** Unicorn AI  
**Bahasa dokumentasi:** Bahasa Indonesia

Selamat datang di pusat dokumentasi VieUnicorn 26. Repositori ini memuat panduan pengguna, referensi bahasa, arsitektur kompilator, runtime, format artefak, dukungan platform, status implementasi, serta aturan pengembangan.

> **Prinsip dokumentasi:** hanya perilaku yang didukung bukti sumber, artefak, atau pengujian yang boleh disebut tersedia. Rancangan, eksperimen, checkpoint, cross-build, dan fitur yang sudah diuji pada perangkat fisik harus dibedakan.

## Mulai dari sini

| Kebutuhan | Dokumentasi |
|---|---|
| Baru mengenal VieUnicorn | [Panduan cepat](PANDUAN/PANDUAN-CEPAT.md) |
| Menyiapkan compiler | [Persiapan dan pemasangan](PANDUAN/PERSIAPAN-DAN-PEMASANGAN.md) |
| Memakai perintah CLI | [Perintah compiler](PANDUAN/PERINTAH-KOMPILER.md) |
| Mengatasi masalah | [Pemecahan masalah](PANDUAN/PEMECAHAN-MASALAH.md) |
| Mempelajari sintaks | [Sintaks dan struktur program](REFERENSI/SINTAKS-DAN-STRUKTUR-PROGRAM.md) |
| Memahami tipe dan operator | [Tipe data, variabel, dan operator](REFERENSI/TIPE-DATA-VARIABEL-OPERATOR.md) |
| Memahami fungsi dan alur program | [Kendali alur dan fungsi](REFERENSI/KENDALI-ALUR-DAN-FUNGSI.md) |
| Memahami larik dan objek | [Larik, objek, dan kegagalan](REFERENSI/LARIK-OBJEK-DAN-KEGAGALAN.md) |
| Melihat pustaka | [Pustaka standar](REFERENSI/PUSTAKA-STANDAR.md) |
| Memahami compiler | [Arsitektur kompilator](ARSITEKTUR/ARSITEKTUR-KOMPILATOR.md) |
| Memahami IR dan CFIR | [Format IR dan aliran seed](ARSITEKTUR/FORMAT-IR-DAN-ALIRAN-SEED.md) |
| Memahami executable native | [Backend native](ARSITEKTUR/BACKEND-NATIVE.md) |
| Memahami Host ABI | [Host ABI dan kapabilitas](ARSITEKTUR/HOST-ABI-DAN-KAPABILITAS.md) |
| Memeriksa dukungan perangkat | [Platform dan target](ARSITEKTUR/PLATFORM-DAN-TARGET.md) |
| Mengikuti proses self-hosting | [Bootstrap dan self-hosting](PENGEMBANGAN/BOOTSTRAP-DAN-SELF-HOSTING.md) |
| Mengetahui kondisi sebenarnya | [Status implementasi](STATUS/STATUS-IMPLEMENTASI.md) |
| Melihat pekerjaan berikutnya | [Peta jalan](STATUS/PETA-JALAN.md) |
| Memahami istilah teknis | [Glosarium](GLOSARIUM.md) |

## Katalog seluruh modul

- [Katalog modul standar (226)](REFERENSI/KATALOG-STANDAR.md)
- [Katalog modul Linux (132)](REFERENSI/KATALOG-LINUX.md)
- [Katalog modul platform (83)](REFERENSI/KATALOG-PLATFORM.md)

Seluruh 441 entri menampilkan deskripsi, API terdata, serta status manifest. Entri katalog tidak otomatis berarti API runtime tersedia.

## Dokumentasi pengembangan

- [Pengujian dan validasi](PENGEMBANGAN/PENGUJIAN-DAN-VALIDASI.md)
- [Keamanan dan batasan](PENGEMBANGAN/KEAMANAN-DAN-BATASAN.md)
- [Panduan kontribusi](PENGEMBANGAN/KONTRIBUSI.md)
- [Mandat Unicorn AI](PENGEMBANGAN/MANDAT-UNICORN-AI.md)
- [Manifest dan ekstensi proyek](PENGEMBANGAN/MANIFEST-DAN-EKSTENSI-PROYEK.md)
- [Catatan perubahan dokumentasi](CATATAN-DOKUMENTASI.md)

## Repositori terkait

- [Sumber compiler VieUnicorn 26](https://github.com/bahasaunicorn/unicorn)
- [Installer VieUnicorn](https://github.com/bahasaunicorn/installer-unicorn)
- [Repositori paket dan unduhan](https://github.com/bahasaunicorn/unduhan-universe-)
- [Organisasi Bahasa Unicorn](https://github.com/bahasaunicorn)

Dokumentasi sintaks dan implementasi yang menjadi rujukan audit tersedia pada repositori sumber, khususnya [docs/SINTAKS.md](https://github.com/bahasaunicorn/unicorn/blob/main/docs/SINTAKS.md), [docs/ARSITEKTUR.md](https://github.com/bahasaunicorn/unicorn/blob/main/docs/ARSITEKTUR.md), [docs/PLATFORM.md](https://github.com/bahasaunicorn/unicorn/blob/main/docs/PLATFORM.md), [docs/PUSTAKA.md](https://github.com/bahasaunicorn/unicorn/blob/main/docs/PUSTAKA.md), dan [docs/MIGRASI-GO.md](https://github.com/bahasaunicorn/unicorn/blob/main/docs/MIGRASI-GO.md).

## Batas acuan

Dokumentasi awal ini disusun dari audit repositori sumber publik pada **8 Desember 2026**. Pada snapshot yang diaudit:

- CLI sumber menyatakan versi **26.0.0-bootstrap.27 (B27)**.
- Dokumen migrasi sumber juga mencatat checkpoint kerja **B28** untuk pipeline seed dan artefak CFIR.
- Native CFIR Runner C11 memiliki dokumentasi mandiri yang menyebut versi runner **v5**.
- Catatan versi runner, checkpoint migrasi, dan versi CLI tidak boleh dianggap sebagai satu nomor versi yang sama.
- Hasil cross-build tidak otomatis berarti binary telah diuji berjalan pada perangkat fisik.
- Compiler belum dinyatakan self-hosting.

Nomor versi dan status dapat berubah setelah sumber diperbarui. Periksa riwayat sumber sebelum menganggap suatu halaman masih sesuai dengan rilis terbaru.

## Prinsip proyek

1. Bahasa, pesan pengguna, dan dokumentasi ditulis dalam Bahasa Indonesia.
2. Sintaks publik tidak diubah diam-diam.
3. Pustaka yang belum diimplementasikan harus ditolak secara jelas, bukan diganti fungsi palsu.
4. Setiap fitur harus mempunyai implementasi nyata dan pengujian yang sesuai.
5. Status rancangan, implementasi parsial, cross-build, dan validasi perangkat fisik dicatat terpisah.
6. Perubahan kompatibilitas, format artefak, atau lisensi harus ditinjau sebelum diterapkan.

## Identitas dokumentasi

Unicorn AI bertugas membantu pemeliharaan, perbaikan, pembaruan, audit celah, dan konsistensi dokumentasi VieUnicorn 26. Mandat ini merupakan pedoman kerja; bukan klaim bahwa compiler memiliki model AI tertanam atau berjalan secara otonom.
