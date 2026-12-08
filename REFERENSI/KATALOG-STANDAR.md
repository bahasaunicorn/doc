# Katalog Modul Standar

**Jumlah modul:** 226

## Cara membaca status

- **runtime-partial:** sebagian API memiliki implementasi runtime; tidak berarti semua fungsi pada modul tersedia.
- **catalogued-pending:** metadata dan API tercatat, tetapi implementasi runtime belum dipindahkan/tersedia.

> Halaman ini dibuat dari `pustaka/manifest.json` pada repositori sumber yang diaudit 8 Desember 2026. Daftar fungsi adalah metadata katalog, bukan jaminan bahwa fungsi dapat dipanggil.

## `standar.acak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka acak dari a sampai b (termasuk keduanya)

**API terdata (3):** `acak_antara`, `koin`, `dadu`

## `standar.acakaman`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka acak dari kernel (getrandom)

**API terdata (4):** `__acak_kernel`, `acak_aman_antara`, `__token_acak`, `token_acak`

## `standar.acakumum`

**Status:** `catalogued-pending`

**Deskripsi katalog:** acak berbenih: benih sama menghasilkan urutan sama (bukan untuk rahasia)

**API terdata (3):** `acak_benih`, `acak_lanjut`, `acak_dalam`

## `standar.alamat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bentuk tuan:port

**API terdata (5):** `__al_potong`, `__titik_dua`, `__tuan_alamat`, `port_alamat_teks`, `tuan_alamat`

## `standar.alamatlayanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** port baku layanan yang umum, 0 kalau tidak dikenal

**API terdata (3):** `__sama_layanan`, `port_layanan`, `nama_layanan`

## `standar.algoritma`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya bilangan prima sampai batas

**API terdata (4):** `adalah_prima`, `prima_berikutnya`, `hitung_prima`, `pangkat_modulo`

## `standar.aliran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca berkas byte demi byte

**API terdata (4):** `aliran_buka`, `aliran_byte`, `aliran_lompat`, `aliran_tutup`

## `standar.aljabar`

**Status:** `runtime-partial`

**Deskripsi katalog:** ax + b = 0, hasil dibulatkan ke arah nol

**API terdata (3):** `selesaikan_linear`, `diskriminan`, `nilai_polinom`

## `standar.animasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan animasi: dipakai bareng standar.html; lama ditulis seperti "1s"

**API terdata (3):** `muncul`, `geser_naik`, `denyut`

## `standar.antrean`

**Status:** `runtime-partial`

**Deskripsi katalog:** antrean: yang pertama masuk keluar duluan. q: [muat][isi][depan]...

**API terdata (4):** `antrean_baru`, `panjang_antrean`, `masuk_antrean`, `keluar_antrean`

## `standar.antrianprioritas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** yang bobotnya paling besar keluar duluan. q: [muat][n][nilai, bobot]...

**API terdata (4):** `antriprio_baru`, `antriprio_masuk`, `antriprio_keluar`, `antriprio_banyak`

## `standar.arahteks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau ada huruf Ibrani atau Arab (ditulis kanan ke kiri), dari byte UTF-8

**API terdata (1):** `kanan_ke_kiri`

## `standar.argon`

**Status:** `catalogued-pending`

**Deskripsi katalog:** i = a + b*16 + c*256 + d*4096

**API terdata (13):** `__ag_urutan`, `__ag_awal`, `__ag_putar`, `__ag_g`, `blake2b_ke`, `__ag_le32`, `__ag_tempel`, `__ag_panjang`, `__ag_campur`, `__ag_aduk`, `__ag_blok`, `__ag_geser32`, `argon2id_ke`

## `standar.argumen`

**Status:** `runtime-partial`

**Deskripsi katalog:** argumen saat program dijalankan; nomor 0 = nama program

**API terdata (4):** `__baca_argumen`, `jumlah_argumen`, `__argumen_ke`, `argumen_ke`

## `standar.aritmetika`

**Status:** `runtime-partial`

**Deskripsi katalog:** faktor persekutuan terbesar

**API terdata (5):** `sisa_bagi`, `pangkat`, `faktorial`, `fpb`, `kpk`

## `standar.arsip`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyak berkas teks dalam satu berkas: tiap isi = nama, baris baru, panjang, baris baru, isi

**API terdata (6):** `__ars_angka`, `arsip_tambah`, `__ars_baca`, `arsip_banyak`, `arsip_ada`, `arsip_ambil`

## `standar.asinkron`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.asinkron: mulai sekarang, ambil hasilnya nanti

**API terdata (6):** `asinkron_mulai`, `asinkron_selesai`, `asinkron_tunggu`, `asinkron_dua`, `asinkron_rantai_dalam`, `asinkron_rantai`

## `standar.atomik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.atomik: angka yang aman diubah banyak utas sekaligus

**API terdata (6):** `atomik_baru`, `atomik_baca`, `atomik_tambah`, `atomik_tukar`, `atomik_ganti_kalau`, `atomik_buang`

## `standar.atribut`

**Status:** `catalogued-pending`

**Deskripsi katalog:** keterangan angka yang ditempel pada (benda, kunci). t: [n][benda, kunci, nilai]

**API terdata (5):** `atribut_baru`, `__atribut_cari`, `atribut_pasang`, `atribut_ada`, `atribut_ambil`

## `standar.autentikasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kepala Basic. Isinya hanya dikodekan, BUKAN disandikan: pakai di jalur aman

**API terdata (3):** `__b64`, `__kepala_dasar`, `kepala_dasar`

## `standar.bagianbanyak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** isi multipart: bagian dipisah --batas, kepala dan badan dipisah baris kosong

**API terdata (5):** `__garis_batas`, `jumlah_bagian_multi`, `__badan_multi`, `__kosong_di`, `badan_multi`

## `standar.bahasa`

**Status:** `runtime-partial`

**Deskripsi katalog:** untuk 0 sampai 999999999

**API terdata (6):** `__kata_bilang`, `__satuan`, `__bilang`, `__terbilang`, `terbilang`, `sapaan`

## `standar.basisdata`

**Status:** `catalogued-pending`

**Deskripsi katalog:** simpanan angka berkunci yang tetap ada di berkas (maks 255 isi)

**API terdata (6):** `bd_buka`, `__bd_letak`, `bd_simpan`, `bd_ambil`, `bd_banyak`, `bd_tutup`

## `standar.berkas`

**Status:** `runtime-partial`

**Deskripsi katalog:** bawaan berkas

**API terdata (7):** `__isi_berkas`, `baca_berkas`, `__simpan`, `tulis_berkas`, `tambah_berkas`, `ukuran_berkas`, `hapus_berkas`

## `standar.berkassementara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nama yang kecil kemungkinannya bentrok: awalan-pid-acak.tmp (berkasnya belum dibuat)

**API terdata (3):** `__tambah_angka`, `__nama_sementara`, `nama_sementara`

## `standar.bilangan`

**Status:** `runtime-partial`

**Deskripsi katalog:** —

**API terdata (4):** `genap`, `ganjil`, `tanda_angka`, `habis_dibagi`

## `standar.bilanganbesar`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka sangat panjang ditulis sebagai teks, hanya 0 ke atas

**API terdata (6):** `__raksasa_tambah`, `__buang_nol`, `__raksasa_kali`, `raksasa_banding`, `raksasa_tambah`, `raksasa_kali`

## `standar.bilanganinterval`

**Status:** `catalogued-pending`

**Deskripsi katalog:** selang tertutup [bawah, atas]

**API terdata (7):** `selang_baru`, `selang_berisi`, `selang_tumpang`, `selang_panjang`, `selang_tambah`, `selang_bawah`, `selang_atas`

## `standar.bit`

**Status:** `runtime-partial`

**Deskripsi katalog:** untuk angka 0 ke atas

**API terdata (8):** `geser_kiri`, `geser_kanan`, `bit_ke`, `__gabung_bit`, `bit_dan`, `bit_atau`, `bit_beda`, `hitung_bit_satu`

## `standar.byte`

**Status:** `catalogued-pending`

**Deskripsi katalog:** deretan byte dengan batas aman. b: [banyak][isi]

**API terdata (5):** `byte_baru`, `byte_banyak`, `byte_isi`, `byte_ambil`, `byte_jumlah`

## `standar.csv`

**Status:** `catalogued-pending`

**Deskripsi katalog:** satu baris dipisah koma (belum mendukung tanda kutip)

**API terdata (3):** `jumlah_kolom`, `__kolom_csv`, `kolom_csv`

## `standar.daftar`

**Status:** `catalogued-pending`

**Deskripsi katalog:** daftar angka yang bisa memanjang sendiri. d: [muat][n][alamat isi]

**API terdata (6):** `daftar_baru`, `daftar_banyak`, `daftar_tambah`, `daftar_ambil`, `daftar_ubah`, `daftar_buang`

## `standar.dekompresi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** penyandian selisih: simpan beda antar angka berurutan, lalu kembalikan

**API terdata (2):** `buat_delta`, `buka_delta`

## `standar.dekripsi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perlu juga: #masukan <standar.enkripsi>. ChaCha20: membuka sama caranya dengan mengunci

**API terdata (1):** `dekripsi_chacha`

## `standar.deserialisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca teks berbentuk nama=vie;umur=3

**API terdata (3):** `__bidang`, `bidang_ada`, `bidang_teks`

## `standar.desimal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** desimal titik tetap dua angka di belakang koma: 1234 berarti 12.34

**API terdata (6):** `desimal_dari_teks`, `desimal_kali`, `desimal_bagi`, `__d_angka`, `__desimal_teks`, `desimal_teks`

## `standar.diagnostik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** keadaan program saat ini

**API terdata (3):** `nomor_proses_ini`, `memori_dipakai_kb`, `berkas_terbuka_sah`

## `standar.direktori`

**Status:** `runtime-partial`

**Deskripsi katalog:** bawaan direktori: hasil 1 berhasil, 0 gagal

**API terdata (3):** `buat_direktori`, `hapus_direktori`, `pindah_direktori`

## `standar.dns`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusun kueri DNS jenis A; wadah minimal panjang nama + 18. hasil = panjang paket

**API terdata (3):** `susun_kueri_dns`, `__di_hosts`, `cari_di_hosts`

## `standar.durasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** d = lama dalam detik

**API terdata (6):** `durasi_jam`, `durasi_menit`, `durasi_detik`, `__dua_durasi`, `__durasi_teks`, `durasi_teks`

## `standar.efek`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan efek: dipakai bareng standar.html

**API terdata (4):** `blur`, `glow`, `bayangan`, `transparan`

## `standar.ekspresireguler`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pola sederhana: . (satu huruf), * (huruf sebelumnya berulang), ^ awal, $ akhir

**API terdata (2):** `__re_di`, `cocok_regex`

## `standar.enkripsi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** ChaCha20 (RFC 8439): kunci 32 byte, nonce 12 byte. jangan pakai nonce sama dua kali

**API terdata (4):** `__cc_putar`, `__cc_seperempat`, `__cc_kata`, `enkripsi_chacha`

## `standar.formatbiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka 0 ke atas dalam byte berubah panjang (varint 7 bit)

**API terdata (2):** `tulis_varint`, `baca_varint`

## `standar.formatteks`

**Status:** `runtime-partial`

**Deskripsi katalog:** 1234567 menjadi 1.234.567

**API terdata (9):** `__rata`, `__rata_kanan`, `__rata_kiri`, `__ulang_teks`, `__ribuan`, `rata_kanan`, `rata_kiri`, `ulang_teks`, `ribuan`

## `standar.formatwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** detik sejak 1970; tambahkan geseran zona sebelum dipakai

**API terdata (4):** `nama_hari`, `nama_bulan`, `__format_jam`, `format_jam`

## `standar.fungsi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** f adalah hasil ambil_fungsi; data berupa larik berisi n angka

**API terdata (7):** `petakan_dengan`, `saring`, `lipat_dengan`, `letak_yang`, `hitung_yang`, `ulang_terapkan`, `sambung_fungsi`

## `standar.gaya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan gaya: dipakai bareng standar.html

**API terdata (5):** `warna`, `latar`, `ukuran_huruf`, `jarak`, `tengah`

## `standar.geometri`

**Status:** `runtime-partial`

**Deskripsi katalog:** angka bulat; lingkaran memakai pi = 355/113

**API terdata (6):** `luas_persegi_panjang`, `keliling_persegi_panjang`, `luas_segitiga`, `luas_lingkaran`, `keliling_lingkaran`, `jarak_kuadrat`

## `standar.graf`

**Status:** `catalogued-pending`

**Deskripsi katalog:** graf tak berarah, simpul bernomor 0 sampai n-1. g: [n][matriks]

**API terdata (5):** `graf_baru`, `graf_sambung`, `graf_tersambung`, `graf_derajat`, `graf_jarak`

## `standar.grafis`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kanvas terminal 80 x 80 titik (huruf braille, 40 kolom x 20 baris)

**API terdata (6):** `kanvas_baru`, `bersihkan_kanvas`, `titik_kanvas`, `garis_kanvas`, `kotak_kanvas`, `tampilkan_kanvas`

## `standar.hash`

**Status:** `runtime-partial`

**Deskripsi katalog:** sidik cepat, BUKAN untuk sandi atau keamanan

**API terdata (2):** `hash_djb2`, `hash_adler32`

## `standar.hasil`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hasil yang bisa sukses atau gagal. h: [sukses][nilai atau kode galat]

**API terdata (6):** `__hasil_buat`, `hasil_sukses`, `hasil_gagal`, `hasil_berhasil`, `hasil_nilai`, `hasil_kode`

## `standar.hasiltertunda`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.hasiltertunda: baru dihitung pas pertama diminta, sesudah itu disimpan

**API terdata (4):** `tunda_baru`, `tunda_ambil`, `tunda_sudah`, `tunda_buang`

## `standar.himpunan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kumpulan angka tanpa kembar. s: [muat][n][isi]...

**API terdata (6):** `himpunan_baru`, `__letak_himpunan`, `ada_di_himpunan`, `isi_ke_himpunan`, `buang_dari_himpunan`, `besar_himpunan`

## `standar.hkdf`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perlu juga: #masukan <standar.hmac>. n paling banyak 8160

**API terdata (1):** `hkdf_ke`

## `standar.hmac`

**Status:** `catalogued-pending`

**Deskripsi katalog:** SHA-256 dan HMAC-SHA256. wadah hasil 32 byte. belum diaudit, jangan untuk rahasia penting

**API terdata (13):** `__s256_putar`, `__s256_tetap`, `__s256_byte`, `__s256`, `sha256_ke`, `hmac_ke`, `__hx`, `__heksa_byte`, `__sha256_heksa`, `__hmac_heksa`, `heksa_byte`, `sha256_heksa`, `hmac_heksa`

## `standar.html`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan html

**API terdata (8):** `judul`, `subjudul`, `paragraf`, `kartu`, `tautan`, `tombol`, `gambar`, `halaman`

## `standar.http`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusun permintaan GET dan mengambil badan jawaban

**API terdata (6):** `__h_tempel`, `__h_baris`, `__permintaan_get`, `__badan_jawaban`, `permintaan_get`, `badan_jawaban`

## `standar.identitas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pengenal acak bentuk UUID versi 4

**API terdata (2):** `__uuid`, `uuid_baru`

## `standar.indeks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka yang selalu terurut, dicari dengan bagi dua. x: [muat][n][isi]

**API terdata (4):** `indeks_baru`, `indeks_tambah`, `indeks_posisi`, `indeks_ambil`

## `standar.ip`

**Status:** `catalogued-pending`

**Deskripsi katalog:** alamat IPv4 sebagai angka; awalan 0 sampai 32

**API terdata (5):** `__blok_ip`, `ip_awal`, `ip_siaran`, `ip_dalam_jaringan`, `ip_dari`

## `standar.ipv4`

**Status:** `catalogued-pending`

**Deskripsi katalog:** -1 kalau bukan alamat yang sah

**API terdata (5):** `ipv4_ke_angka`, `ipv4_pribadi`, `__tulis_ip`, `__angka_ke_ipv4`, `angka_ke_ipv4`

## `standar.ipv6`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memeriksa dan membaca alamat IPv6 tulisan heksa, termasuk singkatan ::

**API terdata (4):** `__nilai_v6`, `__urai_v6`, `ipv6_sah`, `ipv6_kelompok`

## `standar.izin`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka izin: 420 = 644, 384 = 600, 493 = 755

**API terdata (2):** `atur_izin`, `baca_izin`

## `standar.jalur`

**Status:** `catalogued-pending`

**Deskripsi katalog:** potongan jalur berkas seperti a/b/c.un

**API terdata (10):** `__garis_akhir`, `__ambil_jalur`, `__nama_dari_jalur`, `__induk_jalur`, `__akhiran_jalur`, `__gabung_jalur`, `nama_dari_jalur`, `induk_jalur`, `akhiran_jalur`, `gabung_jalur`

## `standar.jammonoton`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jam yang tidak pernah mundur, cocok untuk mengukur lama

**API terdata (2):** `monoton_milidetik`, `selisih_milidetik`

## `standar.janji`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.janji: tempat hasil yang bakal diisi utas lain, cuma sekali

**API terdata (5):** `janji_baru`, `janji_penuhi`, `janji_sudah`, `janji_tunggu`, `janji_buang`

## `standar.jaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan jaringan

**API terdata (18):** `__lepas`, `__alamat`, `__dengar`, `dengar`, `dengar_semua`, `terima`, `__sambung`, `sambung`, `__terima_isi`, `baca_koneksi`, `__kirim_isi`, `__kirim`, `kirim_koneksi`, `tutup_koneksi`, `__ganti_baris`, `__baris`, `balas_web`, `jalur_diminta`

## `standar.jejak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jejak jalannya program ke saluran galat

**API terdata (1):** `jejak_angka`

## `standar.json`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pembaca sederhana: mencari "kunci": pertama, tidak memahami susunan bersarang

**API terdata (5):** `__letak_json`, `json_ada`, `json_angka`, `__json_teks`, `json_teks`

## `standar.kalender`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 0 Minggu, 1 Senin, ... 6 Sabtu

**API terdata (3):** `kabisat`, `hari_dalam_bulan`, `hari_ke`

## `standar.kamus`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kunci teks (paling panjang 55) ke angka, paling banyak 200 isi

**API terdata (6):** `kamus_baru`, `__kamus_cari`, `kamus_pasang`, `kamus_ada`, `kamus_ambil`, `kamus_banyak`

## `standar.kanal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.kanal: antrean kiriman antar utas, ukurannya terbatas

**API terdata (7):** `kanal_baru`, `kanal_kabari_dalam`, `kanal_kirim`, `kanal_terima`, `kanal_tutup`, `kanal_isi`, `kanal_buang`

## `standar.kantor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kantor: AI belajar dari nol, bergaya perusahaan. karyawan = neuron lapisan pertama, CEO = keputusan akhir.

**API terdata (18):** `kb_tambah`, `kb_kurang`, `kb_kali`, `kb_bagi`, `kb_dari_bulat`, `kb_ke_bulat`, `kb_pecahan`, `kb_kurang_dari`, `kb_mutlak`, `kantor_aktif`, `kantor_turunan`, `kantor_loker`, `kantor_undi`, `kantor_buka`, `kantor_laju`, `kantor_bekukan`, `kantor_kerja`, `kantor_evaluasi`

## `standar.karakter`

**Status:** `catalogued-pending`

**Deskripsi katalog:** c = kode huruf

**API terdata (9):** `kode_di`, `adalah_angka`, `adalah_huruf`, `adalah_spasi`, `__ganti_kotak`, `__huruf_besar`, `__huruf_kecil`, `huruf_besar`, `huruf_kecil`

## `standar.kelompoktugas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.kelompoktugas: banyak utas dimulai, lalu ditunggu bareng

**API terdata (5):** `grup_baru`, `grup_tambah`, `grup_banyak`, `grup_tunggu`, `grup_buang`

## `standar.kepala`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baris berbentuk Nama: nilai, nama tidak membedakan huruf besar kecil

**API terdata (3):** `__kecil_kepala`, `__ambil_kepala`, `ambil_kepala`

## `standar.kepemilikan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** catatan pinjaman saat program jalan (bukan diperiksa kompiler): banyak pembaca ATAU satu pengubah

**API terdata (5):** `milik_baru`, `pinjam_baca`, `pinjam_ubah`, `lepas_baca`, `lepas_ubah`

## `standar.kesalahan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** galat: [kode][alamat pesan]

**API terdata (5):** `galat_baru`, `galat_kode`, `__salin_galat`, `__panjang_galat`, `galat_pesan`

## `standar.keselarasan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** k harus lebih dari 0, x 0 ke atas

**API terdata (3):** `sejajar_turun`, `sejajar_naik`, `sisa_ke_kelipatan`

## `standar.keteranganberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hasil -1 kalau berkas tidak ada

**API terdata (6):** `__keterangan`, `ukuran_dari`, `waktu_ubah`, `__jenis_jalur`, `adalah_direktori`, `adalah_berkas_biasa`

## `standar.kolasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bandingkan tanpa membedakan huruf besar kecil

**API terdata (3):** `__kecil_kolasi`, `urut_tanpa_kotak`, `sama_tanpa_kotak`

## `standar.koleksi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** gabungan dan irisan dua larik angka tanpa kembar; hasil = banyaknya

**API terdata (4):** `__ada_di`, `unik`, `irisan`, `gabungan`

## `standar.kompleks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bilangan kompleks bulat. k: [nyata][khayal]

**API terdata (6):** `kompleks_baru`, `bagian_nyata`, `bagian_khayal`, `kompleks_tambah`, `kompleks_kali`, `modulus_kuadrat`

## `standar.kompresi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kompresi panjang-ulang (RLE): aaab menjadi 3a1b. Teksnya tidak boleh berisi angka

**API terdata (5):** `__kompres_rle`, `__olah_rle`, `__buka_rle`, `kompres_rle`, `buka_rle`

## `standar.konfigurasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baris berbentuk kunci=nilai, baris berawalan # dilewati

**API terdata (2):** `__konfigurasi_ambil`, `konfigurasi_ambil`

## `standar.konkurensi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.konkurensi: olah banyak data barengan

**API terdata (2):** `konkurensi_inti`, `petakan_barengan`

## `standar.konstanta`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka tetap yang sering dipakai

**API terdata (5):** `detik_per_hari`, `byte_per_kb`, `angka_terbesar`, `pi_ribuan`, `e_ribuan`

## `standar.konversi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** untuk 1 sampai 3999

**API terdata (10):** `__ke_basis`, `__dari_basis`, `biner_ke_angka`, `heksa_ke_angka`, `angka_ke_biner`, `angka_ke_oktal`, `angka_ke_heksa`, `__romawi_isi`, `__romawi`, `angka_ke_romawi`

## `standar.konversisatuan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bilangan bulat; hasil bagi dibulatkan ke arah nol

**API terdata (7):** `celsius_ke_fahrenheit`, `fahrenheit_ke_celsius`, `km_ke_meter`, `meter_ke_cm`, `jam_ke_detik`, `kb_ke_byte`, `mb_ke_byte`

## `standar.kripto`

**Status:** `catalogued-pending`

**Deskripsi katalog:** segel = enkripsi lalu tanda HMAC (32 byte di belakang). kunci 64 byte: 32 enkripsi, 32 tanda

**API terdata (3):** `__kr_tanda`, `segel`, `buka_segel`

## `standar.kuki`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kepala berbentuk a=1; b=2

**API terdata (2):** `__ambil_kuki_dari`, `ambil_kuki_dari`

## `standar.kunci`

**Status:** `catalogued-pending`

**Deskripsi katalog:** byte acak dari kernel untuk kunci

**API terdata (1):** `kunci_acak`

## `standar.kuncitimbal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.kuncitimbal: cuma satu utas yang boleh masuk pada satu waktu

**API terdata (6):** `timbal_baru`, `timbal_tukar_dalam`, `timbal_ambil`, `timbal_coba`, `timbal_lepas`, `timbal_buang`

## `standar.kursor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** penunjuk posisi yang bisa maju mundur di larik. k: [data][n][posisi]

**API terdata (6):** `kursor_baru`, `kursor_posisi`, `kursor_ke`, `kursor_maju`, `kursor_mundur`, `kursor_nilai`

## `standar.kurva`

**Status:** `catalogued-pending`

**Deskripsi katalog:** X25519 (RFC 7748). kunci 32 byte. belum diaudit, jangan untuk rahasia penting

**API terdata (14):** `__kv_gf`, `__kv_buang`, `__kv_salin`, `__kv_tambah`, `__kv_kurang`, `__kv_bawa`, `__kv_tukar`, `__kv_kemas`, `__kv_urai`, `__kv_kali`, `__kv_pangkat`, `__kv_balik`, `x25519_ke`, `x25519_umum_ke`

## `standar.larik`

**Status:** `runtime-partial`

**Deskripsi katalog:** a dan b = hasil larik(n)

**API terdata (4):** `isi_larik`, `salin_larik`, `larik_sama`, `tukar_larik`

## `standar.layar`

**Status:** `runtime-partial`

**Deskripsi katalog:** bawaan layar

**API terdata (5):** `tulis`, `tulis_angka`, `baris_baru`, `baca_angka`, `baca_baris`

## `standar.lingkungan`

**Status:** `runtime-partial`

**Deskripsi katalog:** variabel lingkungan seperti HOME dan PATH

**API terdata (3):** `__cari_lingkungan`, `ada_lingkungan`, `baca_lingkungan`

## `standar.linux`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan linux

**API terdata (9):** `__isi`, `__tulis_isi`, `__ada`, `__hapus`, `baca_file`, `tulis_file`, `tambah_file`, `ada_file`, `hapus_file`

## `standar.lokal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** format Indonesia: Rp1.500.000

**API terdata (2):** `__rupiah`, `rupiah`

## `standar.matematika`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan matematika

**API terdata (7):** `mutlak`, `terkecil`, `terbesar`, `akar`, `sinus`, `kosinus`, `acak`

## `standar.matriks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baris dan kolom mulai dari 0. m: [baris][kolom][isi]...

**API terdata (5):** `matriks_baru`, `matriks_isi`, `matriks_ambil`, `matriks_tambah`, `matriks_kali`

## `standar.matriksangka`

**Status:** `catalogued-pending`

**Deskripsi katalog:** matriks persegi dalam larik biasa, disimpan per baris

**API terdata (6):** `transpos`, `matriks_satuan`, `jejak_matriks`, `determinan2`, `__m3`, `determinan3`

## `standar.memori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan memori

**API terdata (2):** `pesan`, `bebas`

## `standar.mengambang`

**Status:** `runtime-partial`

**Deskripsi katalog:** fungsi hitung untuk jenis desimal: akar, eksp, ln, sin, cos, tanh, sigmoid. dihitung pakai deret, ketelitian sekitar 12 angka.

**API terdata (8):** `des_mutlak`, `des_akar`, `des_eksp`, `des_ln`, `des_sin`, `des_cos`, `des_tanh`, `des_sigmoid`

## `standar.metadata`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.metadata: nempelin keterangan ke sebuah sasaran (angka apa saja: larik, nilai fungsi, nomor)

**API terdata (8):** `metadata_baru`, `metadata_letak_dalam`, `metadata_pasang`, `metadata_ada`, `metadata_ambil`, `metadata_hapus`, `metadata_banyak`, `metadata_buang`

## `standar.migrasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor versi data disimpan di berkas; naik satu tingkat tiap kali

**API terdata (2):** `versi_skema`, `naikkan_skema`

## `standar.nilai`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memindahkan: asal jadi nol

**API terdata (4):** `tukar_nilai`, `salin_nilai`, `nilai_sama`, `pindah_nilai`

## `standar.nilailokalperutas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.nilailokalperutas: satu nama, nilainya beda di tiap utas

**API terdata (6):** `lokal_baru`, `lokal_cari_dalam`, `lokal_pasang`, `lokal_ambil`, `lokal_lepas`, `lokal_buang`

## `standar.normalisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** buang spasi di ujung dan rapatkan spasi ganda

**API terdata (2):** `__rapatkan_spasi`, `rapatkan_spasi`

## `standar.numerik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** untuk angka 0 ke atas

**API terdata (5):** `akar_kubik`, `log_dua`, `banyak_digit`, `jumlah_digit`, `balik_angka`

## `standar.operator`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menjalankan operator dari kode hurufnya: + 43, - 45, * 42, / 47

**API terdata (2):** `terapkan_operator`, `lipat`

## `standar.opsional`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nilai yang boleh kosong. o: [ada][nilai]

**API terdata (4):** `opsi_isi`, `opsi_kosong`, `opsi_ada`, `opsi_atau`

## `standar.optimasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** soal ransel: tiap barang dipakai paling banyak sekali, hasil = nilai terbesar

**API terdata (1):** `ransel`

## `standar.otorisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hak sebagai bit: 1 baca, 2 tulis, 4 hapus, 8 atur

**API terdata (3):** `punya_hak`, `beri_hak`, `cabut_hak`

## `standar.pasangan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `pasangan_baru`, `pasangan_kiri`, `pasangan_kanan`

## `standar.pbkdf`

**Status:** `catalogued-pending`

**Deskripsi katalog:** PBKDF2-HMAC-SHA256, hasil 32 byte. perlu juga: #masukan <standar.hmac>

**API terdata (1):** `pbkdf2_ke`

## `standar.pecahan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pecahan selalu disederhanakan, penyebut selalu positif. p: [atas][bawah]

**API terdata (8):** `__fpb_pecahan`, `pecahan_baru`, `pembilang`, `penyebut`, `pecahan_tambah`, `pecahan_kurang`, `pecahan_kali`, `pecahan_bagi`

## `standar.pecahanangka`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pecahan sebagai pasangan atas dan bawah (bawah lebih dari 0, angka 0 ke atas)

**API terdata (4):** `__fpb_angka`, `sederhana_atas`, `sederhana_bawah`, `banding_pecahan`

## `standar.pekerja`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.pekerja: beberapa utas tetap yang ngerjain antrean kiriman

**API terdata (5):** `pekerja_putar_dalam`, `pekerja_baru`, `pekerja_kasih`, `pekerja_sudah`, `pekerja_selesai`

## `standar.pemanggilbalik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** daftar fungsi per nomor peristiwa. t: [n][nomor, fungsi]; fungsinya berisi satu isian

**API terdata (4):** `balik_baru`, `balik_daftar`, `balik_picu`, `balik_lepas`

## `standar.pembaca`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (4):** `jumlah_kata`, `__kata_ke`, `jumlah_baris`, `kata_ke`

## `standar.pembentukteks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** mengganti tanda % pertama, kedua, dan seterusnya dengan angka

**API terdata (3):** `__b_angka`, `__bentuk`, `bentuk_angka`

## `standar.pemecahan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memecah teks pada teks pemisah yang boleh lebih dari satu huruf

**API terdata (4):** `__pisah_cocok`, `banyak_pecahan`, `__pecahan_ke`, `pecahan_ke`

## `standar.pemeriksadata`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pemeriksaan bentuk sederhana: satu @ dan ada titik sesudahnya

**API terdata (3):** `sah_angka`, `sah_surel`, `sah_luhn`

## `standar.pemetaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** mengubah setiap isi larik. tujuan boleh sama dengan asal

**API terdata (5):** `__olah_tiap`, `tiap_tambah`, `tiap_kali`, `tiap_kuadrat`, `tiap_mutlak`

## `standar.pemetaanberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** melihat isi berkas langsung sebagai memori (hanya baca)

**API terdata (4):** `lihat_ukuran`, `lihat_berkas`, `lihat_byte`, `lihat_tutup`

## `standar.pemisahteks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pemisah berupa kode huruf, misalnya 44 untuk koma

**API terdata (5):** `jumlah_bagian`, `__bagian_ke`, `__pangkas_spasi`, `bagian_ke`, `pangkas_spasi`

## `standar.pencarian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hasil posisi pertama, atau -1

**API terdata (2):** `cari_angka`, `cari_biner`

## `standar.pencatatan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** catatan ditulis ke saluran galat (stderr)

**API terdata (4):** `__catat`, `catat_info`, `catat_awas`, `catat_salah`

## `standar.penegasan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** berhenti dengan pesan kalau syaratnya tidak terpenuhi

**API terdata (2):** `tegaskan`, `tegaskan_sama`

## `standar.pengamatan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** penghitung kejadian bernomor 0 sampai 63

**API terdata (4):** `amati_baru`, `amati`, `amatan`, `amatan_total`

## `standar.pengecualian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pembantu untuk coba / gagal / kalau_gagal

**API terdata (2):** `pastikan`, `jalankan_aman`

## `standar.pengelompokan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** tujuan = larik(pembagi), diisi banyaknya data per sisa bagi (data 0 ke atas)

**API terdata (3):** `hitung_sama`, `hitung_dalam`, `kelompok_sisa`

## `standar.penggabungan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (5):** `__tempel`, `__gabung_teks`, `__gabung_angka`, `gabung_teks`, `gabung_angka`

## `standar.penghalang`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.penghalang: semua nunggu sampai tepat n utas kumpul, baru jalan lagi

**API terdata (4):** `penghalang_baru`, `penghalang_tunggu`, `penghalang_putaran`, `penghalang_buang`

## `standar.penghentian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `berhenti`, `berhenti_dengan_pesan`

## `standar.penghitungwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** stopwatch milidetik. p: [awal]

**API terdata (4):** `__kini_ms`, `hitung_mulai`, `hitung_lama`, `hitung_ulang`

## `standar.pengingat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pesan yang muncul saat waktunya tiba. p: [n][waktu, alamat pesan]

**API terdata (5):** `pengingat_baru`, `pengingat_tambah`, `pengingat_banyak`, `__ingat_ambil`, `pengingat_ambil`

## `standar.pengodean`

**Status:** `catalogued-pending`

**Deskripsi katalog:** heksa dan basis64

**API terdata (9):** `__angka_heksa`, `__nilai_angka_heksa`, `__ke_heksa`, `__dari_heksa`, `__huruf64`, `__ke_basis64`, `ke_heksa`, `dari_heksa`, `ke_basis64`

## `standar.pengujian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** u: [lulus][gagal]

**API terdata (4):** `uji_baru`, `uji_sama`, `uji_lulus`, `uji_gagal`

## `standar.pengukuran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `selisih_mutlak`, `dalam_toleransi`, `galat_persen`

## `standar.pengulang`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusuri larik satu per satu. u: [larik][banyak][posisi]

**API terdata (4):** `ulang_baru`, `ulang_ada`, `ulang_ambil`, `ulang_awal`

## `standar.penguncianberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kunci lewat berkas penanda: 1 berhasil, 0 sudah dikunci pihak lain

**API terdata (2):** `ambil_kunci`, `lepas_kunci`

## `standar.pengurai`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kalkulator teks: + - * / dan kurung, angka bulat. p: [alamat teks][posisi][galat]

**API terdata (8):** `__u_lihat`, `__u_maju`, `__u_faktor`, `__u_kali`, `__u_jumlah`, `__u_jalankan`, `hitung_ungkapan`, `ungkapan_sah`

## `standar.penguraianwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** "HH:MM:SS" menjadi detik, -1 kalau salah bentuk

**API terdata (3):** `__angka_tetap`, `uraikan_jam`, `uraikan_tanggal`

## `standar.pengurutan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** daftar = hasil larik(n)

**API terdata (2):** `urutkan`, `balik_urutan`

## `standar.penjadwal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** daftar tugas bernomor dengan waktu jatuh tempo (angka bebas). j: [n][nomor, waktu]

**API terdata (4):** `jadwal_baru`, `jadwal_tambah`, `jadwal_banyak`, `jadwal_ambil`

## `standar.penulis`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menulis berkas baris demi baris. hasil buka = nomor berkas, kurang dari 0 kalau gagal

**API terdata (3):** `tulis_buka`, `tulis_baris`, `tulis_tutup`

## `standar.penunjuk`

**Status:** `catalogued-pending`

**Deskripsi katalog:** alamat memori mentah, tiap sel 8 byte. Tidak diperiksa

**API terdata (4):** `baca_penunjuk`, `tulis_penunjuk`, `geser_penunjuk`, `penunjuk_kosong`

## `standar.penutupan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** fungsi yang membawa bekal. fungsinya ditulis dengan isian pertama = bekal

**API terdata (6):** `tutupan_baru`, `tutupan_panggil`, `tutupan_panggil2`, `tutupan_bekal`, `tutupan_ganti_bekal`, `tutupan_buang`

## `standar.penyangga`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusun teks panjang sedikit demi sedikit. p: [muat][panjang][isi]

**API terdata (7):** `penyangga_baru`, `panjang_penyangga`, `__penyangga_byte`, `penyangga_tambah`, `penyangga_tambah_angka`, `__penyangga_teks`, `penyangga_teks`

## `standar.penyaring`

**Status:** `catalogued-pending`

**Deskripsi katalog:** asal dan tujuan = hasil larik, hasil = banyak yang lolos

**API terdata (5):** `__saring`, `saring_genap`, `saring_lebih`, `saring_kurang`, `saring_buang`

## `standar.penyimpananjarang`

**Status:** `catalogued-pending`

**Deskripsi katalog:** larik jarang: indeks boleh sangat besar, hanya yang diisi memakai tempat

**API terdata (5):** `jarang_baru`, `__letak_jarang`, `jarang_isi`, `jarang_ambil`, `jarang_banyak`

## `standar.penyusur`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusuri teks huruf demi huruf. s: [alamat teks][posisi]

**API terdata (6):** `susur_baru`, `susur_lihat`, `susur_habis`, `susur_maju`, `susur_lewati_spasi`, `susur_angka`

## `standar.perantara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perantara (proxy) HTTP: menyusun permintaan CONNECT dan membaca kode balasannya

**API terdata (4):** `__pr_tempel`, `__susun_connect`, `kode_perantara`, `susun_connect`

## `standar.perbandingan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (4):** `bandingkan_angka`, `bandingkan_teks`, `diawali`, `diakhiri`

## `standar.permintaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca baris pertama permintaan HTTP

**API terdata (7):** `__kata_permintaan`, `__metode_permintaan`, `__jalur_permintaan`, `__kueri_permintaan`, `metode_permintaan`, `jalur_permintaan`, `kueri_permintaan`

## `standar.perubahanberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** potret ukuran dan waktu ubah, lalu cek apakah sudah berbeda

**API terdata (3):** `__potret`, `pantau_berkas`, `berkas_berubah`

## `standar.perusahaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perusahaan: AI dari nol bergaya kantor, banyak lapisan. butuh desimal asli (:desimal[]:).

**API terdata (25):** `pf_n`, `pf_jumlah_nilai`, `pf_jumlah_bobot`, `pf_w`, `pf_v`, `pf_mutlak`, `pf_eksp`, `pf_ekstra`, `pf_mode`, `pf_aktif`, `pf_turunan`, `pf_undi`, `perusahaan_laju`, `perusahaan_bekukan`, `perusahaan_kerja`, `perusahaan_hasil`, `pf_akar`, `pf_langkah`, `perusahaan_evaluasi`, `pf_isi_simpan`, `perusahaan_simpan`, `pf_baca_bit`, `perusahaan_muat`, `perusahaan_aktivasi`, `perusahaan_optimasi`

## `standar.pesan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bentuk pesan: jenis, pengirim, isi (angka atau alamat)

**API terdata (5):** `pesan_baru`, `pesan_jenis`, `pesan_dari`, `pesan_isi`, `pesan_buang`

## `standar.peta`

**Status:** `runtime-partial`

**Deskripsi katalog:** peta kunci angka ke nilai angka. p: [muat][n][kunci, nilai]...

**API terdata (7):** `peta_baru`, `__letak_peta`, `peta_isi`, `peta_ambil`, `peta_ada`, `peta_hapus`, `peta_banyak`

## `standar.pohon`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pohon cari biner (belum menyeimbangkan diri). p: [akar][banyak][muat][simpul: nilai, kiri, kanan]...

**API terdata (9):** `pohon_baru`, `pohon_banyak`, `pohon_isi`, `pohon_ada`, `__pohon_ujung`, `pohon_terkecil`, `pohon_terbesar`, `__pohon_telusur`, `pohon_urut`

## `standar.pola`

**Status:** `runtime-partial`

**Deskripsi katalog:** * = huruf apa saja sebanyak apa pun, ? = tepat satu huruf

**API terdata (1):** `cocok_pola`

## `standar.presisi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pembagian bulat dengan cara pembulatan yang dipilih; untuk angka 0 ke atas

**API terdata (4):** `bagi_terdekat`, `bagi_ke_atas`, `bagi_ke_bawah`, `persen_dari`

## `standar.probabilitas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `permutasi`, `kombinasi`, `peluang_persen`

## `standar.profil`

**Status:** `catalogued-pending`

**Deskripsi katalog:** mengukur beberapa bagian program (nomor 0 sampai 31). p: [awal, hitungan, total]

**API terdata (6):** `__mikro`, `profil_baru`, `profil_mulai`, `profil_selesai`, `profil_hitungan`, `profil_mikrodetik`

## `standar.rahasia`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membandingkan tanpa berhenti di byte pertama yang beda; menghapus rahasia setelah dipakai

**API terdata (2):** `sama_rahasia`, `hapus_rahasia`

## `standar.referensi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kotak berisi satu nilai yang bisa dibagi ke fungsi lain

**API terdata (4):** `referensi_baru`, `referensi_ambil`, `referensi_taruh`, `referensi_lepas`

## `standar.refleksi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.refleksi: nanya soal nilai pas program jalan

**API terdata (4):** `refleksi_jumlah_isian`, `refleksi_bisa_dipanggil`, `refleksi_panggil`, `refleksi_panjang_larik`

## `standar.rentang`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pindahkan x dari rentang a..b ke rentang c..d

**API terdata (3):** `dalam_rentang`, `jepit`, `skala`

## `standar.rentangiterasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** dari awal sampai sebelum akhir. r: [sekarang][akhir][langkah]

**API terdata (3):** `rentang_baru`, `rentang_ada`, `rentang_ambil`

## `standar.respons`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menyusun jawaban HTTP lengkap

**API terdata (6):** `__r_teks`, `__r_angka`, `__r_baris`, `__susun_respons`, `status_respons`, `susun_respons`

## `standar.sandi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** sandi geser (Caesar). Hanya untuk permainan, BUKAN pengaman

**API terdata (2):** `__geser_huruf`, `geser_huruf`

## `standar.sapa`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan sapa

**API terdata (1):** `halo`

## `standar.semafor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.semafor: jatah masuk. paling banyak n utas pegang barengan

**API terdata (6):** `jatah_baru`, `jatah_coba`, `jatah_ambil`, `jatah_lepas`, `jatah_sisa`, `jatah_buang`

## `standar.sementara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** folder sementara di dalam folder kerja

**API terdata (2):** `buat_folder_sementara`, `hapus_folder_sementara`

## `standar.serialisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca angka yang dipisah koma, hasil = banyaknya yang terbaca

**API terdata (1):** `teks_ke_larik`

## `standar.sertifikat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca bentuk PEM dan DER saja. TIDAK memeriksa keaslian sertifikat

**API terdata (5):** `__b64_nilai`, `pem_ke_der`, `der_jenis`, `der_kepala`, `der_panjang`

## `standar.simpul`

**Status:** `catalogued-pending`

**Deskripsi katalog:** rantai simpul. s: [nilai][lanjut], 0 berarti ujung

**API terdata (5):** `simpul_baru`, `simpul_nilai`, `simpul_lanjut`, `rantai_panjang`, `rantai_balik`

## `standar.singgahan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** singgahan terbatas, yang paling lama tidak dipakai dibuang. c: [muat][n][jam][kunci, nilai, waktu]

**API terdata (6):** `singgah_baru`, `__singgah_letak`, `__singgah_sentuh`, `singgah_isi`, `singgah_ambil`, `singgah_banyak`

## `standar.sinkronisasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.sinkronisasi: tanda mulai, hitung mundur, dan jatah sekali

**API terdata (12):** `tanda_baru`, `tanda_nyalakan`, `tanda_sudah`, `tanda_tunggu`, `tanda_buang`, `hitungmundur_baru`, `hitungmundur_turun`, `hitungmundur_tunggu`, `hitungmundur_buang`, `sekali_baru`, `sekali_giliran`, `sekali_buang`

## `standar.sinkronwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** rumus NTP: t1 kirim, t2 diterima server, t3 dibalas server, t4 diterima

**API terdata (3):** `selisih_jam`, `tunda_jalan`, `detik_terkoreksi`

## `standar.skema`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memastikan isi kunci=nilai punya kunci yang wajib

**API terdata (2):** `punya_kunci`, `kunci_hilang`

## `standar.soket`

**Status:** `catalogued-pending`

**Deskripsi katalog:** soket mentah IPv4. wadah data berupa alamat memori

**API terdata (8):** `soket_buat`, `soket_tutup`, `__soket_alamat`, `soket_ikat_lokal`, `soket_port`, `soket_tulis`, `soket_baca`, `soket_pasangan`

## `standar.soketweb`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bingkai teks WebSocket (tanpa jabat tangan). panjang pesan paling banyak 65535

**API terdata (4):** `__xor_byte`, `bingkai_teks`, `__buka_bingkai`, `buka_bingkai`

## `standar.sql`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya menyusun perintah SQL, belum mengirim ke basis data

**API terdata (8):** `__sql_tempel`, `__sql_nilai`, `__kutip_sql`, `__susun_pilih`, `__susun_sisip`, `kutip_sql`, `susun_pilih`, `susun_sisip`

## `standar.statistika`

**Status:** `runtime-partial`

**Deskripsi katalog:** data = hasil larik(n), n = banyak yang dipakai (minimal 1)

**API terdata (5):** `jumlah_data`, `rata_rata`, `data_terkecil`, `data_terbesar`, `modus`

## `standar.suratelektronik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya menyusun teksnya, belum mengirim

**API terdata (8):** `__di_at`, `__se_potong`, `__se_tempel`, `__se_baris`, `__susun_surel`, `nama_surel`, `domain_surel`, `susun_surel`

## `standar.tabel`

**Status:** `catalogued-pending`

**Deskripsi katalog:** tabel angka. t: [baris][kolom][isi]

**API terdata (5):** `tabel_baru`, `tabel_isi`, `tabel_ambil`, `tabel_jumlah_kolom`, `tabel_cari`

## `standar.tandadigital`

**Status:** `catalogued-pending`

**Deskripsi katalog:** SHA-512 atas tiga potong yang disambung. p: [alamat1, n1, alamat2, n2, alamat3, n3]

**API terdata (31):** `__td_d`, `__td_d2`, `__td_bx`, `__td_by`, `__td_si`, `__td_l`, `__s5_tetap`, `__s5_awal`, `__s5_geser`, `__s5_putar`, `__s5_byte`, `__s5`, `__s5_tiga`, `sha512_ke`, `__td_titik`, `__td_tambah`, `__td_paritas`, `__td_kemas`, `__td_skalar`, `__td_set`, `__td_tukar`, `__td_dasar`, `__td_buang`, `__td_modl`, `__td_kecilkan`, `__td_rahasia`, `ed25519_umum_ke`, `ed25519_tanda_ke`, `__td_beda`, `__td_urai`, `ed25519_sah`

## `standar.tanggal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** detik = detik sejak 1970 (UTC). Untuk WIB tambahkan 25200

**API terdata (8):** `__pecah_tanggal`, `tahun_dari`, `bulan_dari`, `hari_dari`, `detik_epok`, `__dua_angka`, `__tanggal_teks`, `tanggal_teks`

## `standar.tataaksara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** huruf pertama tiap kata dibesarkan

**API terdata (2):** `__judulkan`, `judulkan`

## `standar.tcp`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perlu juga: #masukan <standar.soket>

**API terdata (3):** `tcp_dengar_lokal`, `tcp_hubungi`, `tcp_jawab`

## `standar.teks`

**Status:** `runtime-partial`

**Deskripsi katalog:** bawaan teks

**API terdata (22):** `__panjang`, `__sama`, `panjang`, `teks_sama`, `__gabung`, `__cetak`, `__salin`, `potong`, `__cari`, `cari`, `__tulis_angka`, `angka_ke_teks`, `__angka`, `teks_ke_angka`, `__baca`, `baca_teks`, `__satu_huruf`, `ganti_baris`, `kutip`, `__tulis_bulat`, `__tulis_desimal`, `__cetak_desimal`

## `standar.templat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** h = 0 berarti hanya menghitung panjang hasil

**API terdata (4):** `__cocok_di`, `__ganti_isi`, `ganti_semua`, `isi_templat`

## `standar.terminal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** warna teks terminal (kode ANSI)

**API terdata (5):** `__ansi`, `teks_merah`, `teks_hijau`, `teks_kuning`, `teks_biru`

## `standar.tipe`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menebak jenis isi teks: 0 kosong, 1 angka bulat, 2 desimal, 3 boolean, 4 teks biasa

**API terdata (2):** `__sama_tipe`, `tebak_tipe`

## `standar.tipemedia`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `__akhiran_media`, `tipe_media`

## `standar.token`

**Status:** `catalogued-pending`

**Deskripsi katalog:** token berbentuk isi.tanda. perlu juga: standar.hmac dan standar.rahasia

**API terdata (3):** `__susun_token`, `token_sah`, `susun_token`

## `standar.tolokukur`

**Status:** `catalogued-pending`

**Deskripsi katalog:** ringkasan hasil pengukuran. t: [banyak][jumlah][tercepat][terlambat]

**API terdata (5):** `tolok_baru`, `tolok_catat`, `tolok_rata`, `tolok_tercepat`, `tolok_terlambat`

## `standar.toml`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pembaca sederhana: kunci = nilai di awal baris, belum mengenal [bagian]

**API terdata (2):** `__toml_ambil`, `toml_ambil`

## `standar.transaksi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** potret larik supaya perubahan bisa dibatalkan. t: [data][n][salinan]...

**API terdata (4):** `__salin_sel`, `transaksi_mulai`, `transaksi_batal`, `transaksi_simpan`

## `standar.trigonometri`

**Status:** `catalogued-pending`

**Deskripsi katalog:** sudut dalam derajat, hasil dikali 1000 (perkiraan Bhaskara)

**API terdata (4):** `__sin_setengah`, `sin_derajat`, `cos_derajat`, `tan_derajat`

## `standar.tugas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.tugas: kerjaan yang disiapkan dulu, dijalankan belakangan

**API terdata (5):** `tugas_baru`, `tugas_mulai`, `tugas_hasil`, `tugas_keadaan`, `tugas_buang`

## `standar.tumpukan`

**Status:** `runtime-partial`

**Deskripsi katalog:** tumpukan: yang terakhir masuk keluar duluan. t: [muat][isi]...

**API terdata (5):** `tumpukan_baru`, `dorong`, `isi_tumpukan`, `lihat_atas`, `ambil_atas`

## `standar.tupel`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (4):** `tupel_baru`, `tupel_banyak`, `tupel_isi`, `tupel_ambil`

## `standar.udp`

**Status:** `catalogued-pending`

**Deskripsi katalog:** perlu juga: #masukan <standar.soket>

**API terdata (3):** `udp_buka_lokal`, `udp_kirim_lokal`, `udp_ambil`

## `standar.ui`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan ui: dipakai bareng standar.html

**API terdata (9):** `formulir`, `isian`, `tombol_kirim`, `menu`, `daftar`, `butir`, `__heksa`, `__nilai`, `nilai_isian`

## `standar.ukuran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (5):** `byte_per_angka`, `byte_larik`, `byte_teks`, `__ukuran_manusia`, `ukuran_manusia`

## `standar.unicode`

**Status:** `catalogued-pending`

**Deskripsi katalog:** teks UTF-8 dari satu kode unicode

**API terdata (2):** `__tulis_kode`, `huruf_dari_kode`

## `standar.uri`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bentuk skema://tuan:port/jalur?kueri

**API terdata (12):** `__uri_awal_tuan`, `__uri_henti`, `__uri_potong`, `__skema_uri`, `__tuan_uri`, `__jalur_uri`, `__kueri_uri`, `port_uri`, `skema_uri`, `tuan_uri`, `jalur_uri`, `kueri_uri`

## `standar.url`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (7):** `__url_aman`, `__url_heksa`, `__url_angka`, `__enkode_url`, `__dekode_url`, `enkode_url`, `dekode_url`

## `standar.utas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** standar.utas: ngerjain beberapa hal barengan. memorinya dipakai bareng.

**API terdata (6):** `utas_masuk_dalam`, `utas_baru`, `utas_jalan`, `utas_tunggu`, `utas_giliran`, `utas_aku`

## `standar.utf16`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya satuan UTF-16 yang dibutuhkan teks UTF-8

**API terdata (4):** `panjang_utf16`, `utf16_atas`, `utf16_bawah`, `gabung_utf16`

## `standar.utf8`

**Status:** `catalogued-pending`

**Deskripsi katalog:** huruf UTF-8 bisa lebih dari satu byte

**API terdata (2):** `jumlah_huruf_utf8`, `kode_utf8`

## `standar.varian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nilai yang bisa angka (jenis 1) atau teks (jenis 2). v: [jenis][isi]

**API terdata (7):** `__varian`, `varian_dari_angka`, `varian_dari_teks`, `varian_jenis`, `varian_angka`, `__varian_teks`, `varian_teks`

## `standar.vektor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** vektor = hasil larik(n)

**API terdata (5):** `hasil_titik`, `tambah_vektor`, `kurang_vektor`, `kali_skalar`, `panjang_kuadrat`

## `standar.verifikasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memeriksa tanda HMAC. perlu juga: standar.hmac dan standar.rahasia

**API terdata (1):** `tanda_cocok`

## `standar.versi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau a lebih baru, -1 kalau lebih lama, 0 kalau sama

**API terdata (2):** `__bagian_versi`, `banding_versi`

## `standar.waktu`

**Status:** `runtime-partial`

**Deskripsi katalog:** bawaan waktu

**API terdata (4):** `detik_sekarang`, `jam_sekarang`, `menit_sekarang`, `tidur_milidetik`

## `standar.xml`

**Status:** `catalogued-pending`

**Deskripsi katalog:** isi tag <nama> pertama, belum mendukung atribut atau tag bersarang sama nama

**API terdata (4):** `__letak_tag`, `ada_tag`, `__isi_tag`, `isi_tag`

## `standar.yaml`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pembaca sederhana: kunci: nilai di awal baris, belum mengenal indentasi

**API terdata (2):** `__yaml_ambil`, `yaml_ambil`

## `standar.zona`

**Status:** `catalogued-pending`

**Deskripsi katalog:** geser detik UTC ke zona Indonesia

**API terdata (5):** `ke_wib`, `ke_wita`, `ke_wit`, `jam_di`, `menit_di`
