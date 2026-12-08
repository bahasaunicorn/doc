# Katalog Modul Platform

**Jumlah modul:** 83

## Cara membaca status

- **runtime-partial:** sebagian API memiliki implementasi runtime; tidak berarti semua fungsi pada modul tersedia.
- **catalogued-pending:** metadata dan API tercatat, tetapi implementasi runtime belum dipindahkan/tersedia.

> Halaman ini dibuat dari `pustaka/manifest.json` pada repositori sumber yang diaudit 8 Desember 2026. Daftar fungsi adalah metadata katalog, bukan jaminan bahwa fungsi dapat dipanggil.

## `platform.aarch64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_aarch64`

## `platform.abi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** aturan panggilan AAPCS64

**API terdata (3):** `lebar_register`, `perataan_tumpukan`, `argumen_lewat_register`

## `platform.android`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka pertama versi kernel

**API terdata (2):** `di_android`, `versi_kernel`

## `platform.androidarm64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau Android di mesin aarch64

**API terdata (1):** `di_androidarm64`

## `platform.antarmukabiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 64 atau 32 untuk berkas ELF, 0 kalau bukan ELF

**API terdata (2):** `__baca_abi`, `lebar_elf`

## `platform.arm32`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_arm32`

## `platform.arm64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau kernel melaporkan mesin "aarch64"

**API terdata (2):** `di_arm64`, `lebar_penunjuk`

## `platform.atomik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** instruksi atomik LSE, khusus arm64

**API terdata (2):** `__aux_atomik`, `ada_atomik_lse`

## `platform.berkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `pemisah_jalur`, `panjang_nama_maksimum`

## `platform.bluetooth`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa pustakanya ada, belum memakai perangkatnya

**API terdata (1):** `ada_pustaka_bluetooth`

## `platform.elf`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor mesin dari berkas ELF (183 = arm64, 62 = x86-64); 0 kalau bukan ELF

**API terdata (2):** `mesin_elf`, `berkas_elf`

## `platform.fituratomik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__atm_hwcap`, `ada_muatan_berurutan_rcpc`, `ada_atomik_tak_selaras`

## `platform.fiturcpu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** cari kata (misalnya "aes" atau "asimd") di /proc/cpuinfo

**API terdata (1):** `punya_fitur`

## `platform.fiturkriptografi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** instruksi kripto di prosesor, khusus arm64

**API terdata (5):** `__aux_kripto`, `ada_aes`, `ada_sha1`, `ada_sha2`, `ada_crc32`

## `platform.formatbiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 ELF, 2 PE (windows), 3 Mach-O (apple), 4 wasm, 0 tidak dikenal

**API terdata (1):** `jenis_biner`

## `platform.freebsd`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_freebsd`

## `platform.instruksi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baca satu instruksi dari berkas pada posisi tertentu, -1 kalau gagal

**API terdata (2):** `byte_per_instruksi`, `baca_instruksi`

## `platform.izin`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau program boleh menulis ke penyimpanan bersama Android

**API terdata (1):** `bisa_tulis_penyimpanan_bersama`

## `platform.jaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `sasaran_punya_wlan`, `sasaran_punya_seluler`

## `platform.kamera`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa pustaka kamera Android ada, belum memakai kamera

**API terdata (1):** `ada_pustaka_kamera`

## `platform.keamanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `sasaran_pakai_selinux`, `sasaran_pakai_apparmor`

## `platform.keamananperangkat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** autentikasi penunjuk (PAC), khusus arm64

**API terdata (2):** `__aux_aman`, `ada_autentikasi_penunjuk`

## `platform.kesesuaian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau versi kernel minimal utama.minor

**API terdata (1):** `kernel_minimal`

## `platform.layartampilan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__plt_baris`, `ukuran_layar_bingkai`

## `platform.linux`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_linux`

## `platform.linuxarm64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** Linux arm64 yang bukan Android

**API terdata (1):** `di_linuxarm64`

## `platform.loongarch64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_loongarch64`

## `platform.macho`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `__baca_macho`, `berkas_macho`

## `platform.macos`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_macos`

## `platform.memori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__info_memori`, `total_memori_mb`, `bebas_memori_mb`

## `platform.mips64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_mips64`

## `platform.neon`

**Status:** `catalogued-pending`

**Deskripsi katalog:** dibaca dari kernel (HWCAP), khusus arm64

**API terdata (2):** `__aux_neon`, `ada_neon`

## `platform.netbsd`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_netbsd`

## `platform.nfc`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa pustakanya ada, belum memakai perangkatnya

**API terdata (1):** `ada_pustaka_nfc`

## `platform.objek`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jenis ELF: 1 objek, 2 program, 3 pustaka bersama / PIE, 0 bukan ELF

**API terdata (1):** `jenis_objek`

## `platform.openbsd`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_openbsd`

## `platform.opengl`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `ada_opengl_es`

## `platform.opengles`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa berkas pustakanya ada

**API terdata (1):** `ada_opengles`

## `platform.panggilan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** aturan AAPCS64: register untuk argumen ke-n (mulai 0), -1 berarti lewat tumpukan

**API terdata (4):** `register_argumen`, `register_hasil`, `register_nomor_panggilan_kernel`, `register_dijaga`

## `platform.panggilansistem`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor panggilan kernel untuk arm64

**API terdata (5):** `nomor_buka`, `nomor_tutup`, `nomor_baca`, `nomor_tulis`, `nomor_keluar`

## `platform.pe`

**Status:** `catalogued-pending`

**Deskripsi katalog:** cuma memeriksa tanda "MZ" di awal berkas

**API terdata (1):** `berkas_pe`

## `platform.pemasangan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `ada_pengelola_paket`

## `platform.pembongkar`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kenali jenis instruksi: 1 ret, 2 nop, 3 svc, 4 movz 64, 5 add, 6 sub, 7 lompat b, 8 bl, 0 lain

**API terdata (2):** `jenis_instruksi`, `register_tujuan`

## `platform.pembongkaran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca kepala berkas ELF 64 bit; -1 kalau bukan ELF atau tidak bisa dibuka

**API terdata (5):** `__elf_angka`, `elf_mesin`, `elf_titik_masuk`, `elf_banyak_segmen`, `elf_banyak_bagian`

## `platform.pemuat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya program header, -1 kalau bukan ELF 64

**API terdata (1):** `segmen_elf`

## `platform.pengaturdaya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (5):** `__pgd_angka`, `__pgd_baris`, `frekuensi_kini`, `frekuensi_tertinggi`, `pengatur_frekuensi`

## `platform.pengaturwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** lama perangkat menyala

**API terdata (1):** `detik_menyala`

## `platform.pengecualian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor sinyal untuk kesalahan umum di Linux

**API terdata (5):** `sinyal_instruksi_salah`, `sinyal_bus`, `sinyal_hitung`, `sinyal_segmentasi`, `kode_keluar_sinyal`

## `platform.pengelolasumberdaya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `memori_tersedia_kb`

## `platform.pengolahgrafis`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau ada berkas perangkat grafis (Adreno, Mali, atau DRI)

**API terdata (1):** `ada_pengolah_grafis`

## `platform.penjajaran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** untuk angka tidak negatif dan kelipatan lebih dari 0

**API terdata (3):** `bulat_bawah`, `bulat_atas`, `sudah_sejajar`

## `platform.penyimpanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `ukuran_blok`

## `platform.perakit`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membuat kode mesin arm64 (satu instruksi = angka 32 bit)

**API terdata (6):** `rakit_movz`, `rakit_add`, `rakit_sub`, `rakit_ret`, `rakit_nop`, `rakit_svc`

## `platform.perangkatbergerak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** sekarang baru mengenali Android

**API terdata (1):** `di_perangkat_bergerak`

## `platform.powerpc64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_powerpc64`

## `platform.proses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya utas proses ini, dari /proc/self/stat

**API terdata (1):** `jumlah_utas`

## `platform.pustakaasli`

**Status:** `catalogued-pending`

**Deskripsi katalog:** cari nama pustaka (misalnya libc.so) di /system/lib64

**API terdata (1):** `ada_pustaka_asli`

## `platform.register`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nama register umum arm64 ke nomornya

**API terdata (4):** `register_penunjuk_bingkai`, `register_tautan`, `register_tumpukan`, `register_sah`

## `platform.relokasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya section header (tempat tabel relokasi), -1 kalau bukan ELF

**API terdata (1):** `seksi_elf`

## `platform.riscv32`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_riscv32`

## `platform.riscv64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_riscv64`

## `platform.s390x`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_s390x`

## `platform.sensor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa pustakanya ada, belum memakai perangkatnya

**API terdata (1):** `ada_pustaka_sensor`

## `platform.sentuhan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__snt_isi`, `mungkin_ada_sentuhan`

## `platform.simbol`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor seksi tabel nama, -1 kalau bukan ELF

**API terdata (1):** `indeks_nama_seksi`

## `platform.simd`

**Status:** `catalogued-pending`

**Deskripsi katalog:** dibaca dari kernel (HWCAP), khusus arm64

**API terdata (2):** `__aux_simd`, `ada_simd`

## `platform.singgahan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__sgh_angka`, `lebar_baris_singgahan`

## `platform.suara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa pustaka suara Android ada, belum memutar suara

**API terdata (1):** `ada_aaudio`

## `platform.susunanmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** alamat awal tabel segmen program ini

**API terdata (3):** `__aux_susunan`, `ukuran_halaman_mesin`, `alamat_segmen_program`

## `platform.sve`

**Status:** `catalogued-pending`

**Deskripsi katalog:** vektor SVE, khusus arm64

**API terdata (2):** `__aux_sve`, `ada_sve`

## `platform.tataregister`

**Status:** `catalogued-pending`

**Deskripsi katalog:** peran register x0 sampai x30 menurut aturan ARM64. perlu juga: #masukan <standar.teks>

**API terdata (1):** `peran_register`

## `platform.tautan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** ELF 64 bit: 1 tertaut statis, 0 butuh pemuat dinamis, -1 bukan ELF 64

**API terdata (1):** `tertaut_statis`

## `platform.thumb`

**Status:** `catalogued-pending`

**Deskripsi katalog:** panjang instruksi Thumb dari setengah kata pertamanya: 2 atau 4 byte

**API terdata (1):** `panjang_thumb`

## `platform.urutanbytebesar`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `baca_besar16`, `baca_besar32`, `tulis_besar32`

## `platform.urutanbytekecil`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `baca_kecil16`, `baca_kecil32`, `tulis_kecil32`

## `platform.usb`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `sasaran_punya_usb`

## `platform.virtualisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `ada_virtualisasi`

## `platform.vulkan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya memeriksa berkas pustakanya ada

**API terdata (1):** `ada_vulkan`

## `platform.wasm32`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `berkas_wasm`

## `platform.wasm64`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_wasm64`

## `platform.windows`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_windows`

## `platform.x86`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_x86`

## `platform.x8664`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `di_x8664`
