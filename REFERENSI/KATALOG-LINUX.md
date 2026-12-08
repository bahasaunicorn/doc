# Katalog Modul Linux

**Jumlah modul:** 132

## Cara membaca status

- **runtime-partial:** sebagian API memiliki implementasi runtime; tidak berarti semua fungsi pada modul tersedia.
- **catalogued-pending:** metadata dan API tercatat, tetapi implementasi runtime belum dipindahkan/tersedia.

> Halaman ini dibuat dari `pustaka/manifest.json` pada repositori sumber yang diaudit 8 Desember 2026. Daftar fungsi adalah metadata katalog, bukan jaminan bahwa fungsi dapat dipanggil.

## `linux.acak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `isi_acak`

## `linux.afinitasprosesor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor inti prosesor yang sedang menjalankan program ini

**API terdata (1):** `inti_sekarang`

## `linux.alamat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** urutan byte jaringan (besar dulu)

**API terdata (2):** `tukar_byte16`, `tukar_byte32`

## `linux.alokasimemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** batas data program (brk)

**API terdata (2):** `batas_data`, `tambah_data`

## `linux.antarmukajaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (4):** `__amj_isi`, `__amj_angka`, `banyak_antarmuka`, `mtu_lokal`

## `linux.antreanmasukankeluaran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menulis dua potongan sekaligus dalam satu panggilan

**API terdata (1):** `tulis_dua`

## `linux.arsitektur`

**Status:** `catalogued-pending`

**Deskripsi katalog:** salin nama arsitektur ke wadah (minimal 65 byte), hasil = panjangnya

**API terdata (1):** `salin_arsitektur`

## `linux.atributluas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `atribut_berkas_tulis`, `atribut_berkas_baca`, `atribut_berkas_hapus`

## `linux.awalnyala`

**Status:** `catalogued-pending`

**Deskripsi katalog:** detik sejak perangkat menyala, termasuk saat tidur

**API terdata (1):** `detik_sejak_nyala`

## `linux.awalram`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `ada_awal_ram`

## `linux.batasmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** batas lunak; -1 berarti tidak dibatasi

**API terdata (4):** `__batas`, `batas_ruang_alamat`, `batas_tumpukan_memori`, `batas_berkas_terbuka`

## `linux.baterai`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (5):** `__btr_angka`, `__btr_baris`, `persen_baterai`, `suhu_baterai`, `keadaan_baterai`

## `linux.berkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** linux.berkas: hasil mentah dari kernel, negatif berarti gagal

**API terdata (5):** `buka_fd`, `baca_fd`, `tulis_fd`, `geser_fd`, `tutup_fd`

## `linux.berkasinti`

**Status:** `catalogued-pending`

**Deskripsi katalog:** paksa isi berkas ditulis ke penyimpanan; 0 = berhasil

**API terdata (2):** `sinkron_berkas`, `sinkron_data`

## `linux.berkasmaya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau jalur itu berada di sistem berkas /proc

**API terdata (1):** `di_berkas_proc`

## `linux.bus`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__bsx_isi`, `banyak_jenis_bus`

## `linux.daya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__dya_baris`, `mode_tidur_tersedia`

## `linux.direktori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `buat_dir`, `hapus_dir`, `pindah_dir`

## `linux.elf`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__aux_elf`, `jumlah_segmen_program`, `byte_entri_segmen`

## `linux.ethernet`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__eth_angka`, `ada_ethernet`, `kecepatan_ethernet`

## `linux.gpio`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__gpo_isi`, `ada_gpio`, `banyak_isi_gpio`

## `linux.grupproses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `grup_proses`, `sesi_proses`

## `linux.halaman`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `__aux_halaman`, `ukuran_halaman`

## `linux.halamanbesar`

**Status:** `catalogued-pending`

**Deskripsi katalog:** ukuran halaman besar dalam KB dari /proc/meminfo, 0 kalau tidak ada

**API terdata (1):** `ukuran_halaman_besar_kb`

## `linux.interupsi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__itr_hitung`, `baris_interupsi`

## `linux.inti`

**Status:** `catalogued-pending`

**Deskripsi katalog:** salin versi kernel ke wadah (minimal 65 byte), hasil = panjangnya

**API terdata (1):** `salin_versi_inti`

## `linux.ipc`

**Status:** `catalogued-pending`

**Deskripsi katalog:** sepasang soket tersambung; wadah minimal 8 byte, 0 = berhasil

**API terdata (3):** `pasangan_soket`, `ujung_satu`, `ujung_dua`

## `linux.ipv4`

**Status:** `catalogued-pending`

**Deskripsi katalog:** susun alamat soket IPv4 (16 byte) di wadah

**API terdata (2):** `isi_alamat_ipv4`, `port_alamat`

## `linux.ipv6`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kurang dari 0 kalau kernel tidak mengizinkan

**API terdata (1):** `buat_soket_ipv6`

## `linux.isolasi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (4):** `__isl_isi`, `__isl_baris`, `banyak_ruang_nama`, `kelompok_kendali`

## `linux.izinakses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** izin angka: 384 = hanya pemilik baca tulis, 420 = 644, 493 = 755

**API terdata (4):** `boleh_baca`, `boleh_tulis`, `boleh_jalan`, `ubah_izin`

## `linux.jaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** supaya baca atau terima tidak menunggu; 0 = berhasil

**API terdata (1):** `jadikan_tanpa_tunggu`

## `linux.kapabilitasproses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bit kapabilitas efektif dari /proc/self/status, 0 untuk aplikasi biasa

**API terdata (1):** `kapabilitas_efektif`

## `linux.keamanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** apakah proses boleh dibuang isinya (core dump) dan ditelusuri

**API terdata (2):** `bisa_dibuang`, `larang_dibuang`

## `linux.kebocoranmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** catat ukuran memori virtual, lalu lihat selisihnya (satuan halaman)

**API terdata (2):** `halaman_terpakai`, `selisih_halaman`

## `linux.kelaspelaksanaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** rentang prioritas tiap kebijakan jadwal (0 biasa, 1 FIFO, 2 bergilir)

**API terdata (2):** `prioritas_tertinggi`, `prioritas_terendah`

## `linux.keluaran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `tulis_keluaran`, `tulis_galat`

## `linux.kemampuan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__kmp_status`, `kemampuan_efektif`, `kemampuan_diizinkan`

## `linux.kendalagrup`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya byte keterangan cgroup proses ini, 0 kalau tidak bisa dibaca

**API terdata (1):** `baca_cgroup`

## `linux.kendalapekerjaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `kelompok_proses`, `sesi_kendali`

## `linux.kerangkakeamanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__krk_baris`, `ada_selinux`, `konteks_keamanan`

## `linux.kerusakan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__rsk_baris`, `pola_berkas_inti`

## `linux.keterhubungan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__kth_hitung`, `banyak_titik_pasang`

## `linux.konsol`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau fd (0 masukan, 1 keluaran) tersambung ke terminal

**API terdata (1):** `adalah_terminal`

## `linux.konteks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** berapa kali proses ini rela atau dipaksa berganti giliran

**API terdata (3):** `__pergantian`, `pergantian_sukarela`, `pergantian_paksa`

## `linux.kuota`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `batas_ukuran_berkas`

## `linux.layananawal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__lya_baris`, `nama_layanan_awal`

## `linux.layarbingkai`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `ada_layar_bingkai`

## `linux.layartampilan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__lyt_isi`, `banyak_jalur_tampilan`

## `linux.masukan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baca mentah dari masukan standar, hasil = banyak byte

**API terdata (1):** `baca_masukan`

## `linux.masukankeluaran`

**Status:** `catalogued-pending`

**Deskripsi katalog:** baca tulis di posisi tertentu tanpa menggeser posisi berkas

**API terdata (2):** `baca_di`, `tulis_di`

## `linux.memori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** bawaan linux.memori: kendali memori langsung ke kernel, tanpa pengaman

**API terdata (5):** `petakan`, `lepas`, `lindungi`, `isi_memori`, `salin_memori`

## `linux.memoribersama`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `petakan_bersama`, `lepas_bersama`

## `linux.memoribersamaantarproses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memori bersama lewat berkas memori tanpa nama (memfd); fd bisa diwariskan atau dikirim

**API terdata (3):** `bersama_buat`, `bersama_pasang`, `bersama_lepas`

## `linux.memorifisik`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__info_ram`, `ram_total_kb`, `ram_bebas_kb`

## `linux.memoriterpetakan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** simpan perubahan peta berkas ke penyimpanan; 0 = berhasil

**API terdata (1):** `sinkron_peta`

## `linux.memorivirtual`

**Status:** `catalogued-pending`

**Deskripsi katalog:** dari /proc/self/statm, satuannya halaman

**API terdata (3):** `__statm`, `halaman_virtual`, `halaman_di_ram`

## `linux.modulinti`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__mdi_hitung`, `banyak_modul_inti`

## `linux.namajaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** salin nama mesin ke wadah (minimal 65 byte), hasil = panjangnya

**API terdata (1):** `salin_nama_mesin`

## `linux.nirkabel`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__nrk_baris`, `ada_nirkabel`, `keadaan_nirkabel`

## `linux.numa`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__nma_isi`, `ada_numa`

## `linux.paket`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jumlah periksa 16 bit seperti pada kepala IP

**API terdata (1):** `jumlah_periksa_internet`

## `linux.panggilanlangsung`

**Status:** `catalogued-pending`

**Deskripsi katalog:** panggilan kernel dengan enam isian

**API terdata (1):** `panggil6`

## `linux.panggilansistem`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memanggil kernel dengan nomor panggilan sendiri; salah nomor bisa merusak

**API terdata (4):** `panggil0`, `panggil1`, `panggil2`, `panggil3`

## `linux.pci`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pci_isi`, `banyak_perangkat_pci`

## `linux.pemantauanproses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau proses itu ada dan boleh kita sinyali

**API terdata (1):** `ada_proses`

## `linux.pemantauperistiwa`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau fd sudah bisa dibaca dalam batas waktu (milidetik)

**API terdata (1):** `siap_dibaca`

## `linux.pemasangan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** banyaknya titik pasang yang terlihat proses ini

**API terdata (1):** `jumlah_pemasangan`

## `linux.pembagianmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** berkas yang hanya ada di memori (memfd), bisa dipetakan atau ditulis

**API terdata (1):** `berkas_memori`

## `linux.pembatasan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** mode seccomp: 0 bebas, 2 disaring (biasa di Android)

**API terdata (2):** `mode_pembatasan`, `tanpa_hak_baru`

## `linux.pembebasanmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kembalikan isi halaman ke kernel; halaman anonim jadi nol lagi

**API terdata (1):** `buang_halaman`

## `linux.pemeriksaan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka dari baris Nama: di /proc/self/status, -1 kalau tidak ada

**API terdata (1):** `status_angka`

## `linux.pemeriksaanhak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__phk_status`, `hak_baru_dilarang`, `batas_kemampuan`

## `linux.pemetaanberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** fd harus sudah dibuka baca tulis; perubahan di memori ikut tersimpan ke berkas

**API terdata (2):** `petakan_berkas`, `lepas_berkas`

## `linux.pemetaanmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** memperbesar petak memori, boleh pindah alamat

**API terdata (1):** `perbesar_petak`

## `linux.pemuatanbiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membaca kepala program ELF 64 bit; berguna untuk melihat apa yang akan dimuat

**API terdata (2):** `__pmb_kecil`, `segmen_berjenis`

## `linux.penelusur`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor proses yang sedang menelusuri (debugger), 0 kalau tidak ada

**API terdata (1):** `pid_penelusur`

## `linux.pengaitbiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nama penafsir (pemuat pustaka bersama) sebuah ELF; kosong kalau berdiri sendiri

**API terdata (3):** `__pkb_kecil`, `__penafsir_elf`, `penafsir_elf`

## `linux.pengalokasihalaman`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau halaman di alamat itu sedang berada di RAM

**API terdata (1):** `halaman_ada_di_ram`

## `linux.pengamataninti`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pgi_baris`, `versi_inti`

## `linux.pengamatjaringan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka dari /proc/net/dev; -1 kalau ditutup sistem atau antarmuka tidak ada

**API terdata (4):** `__pgj_cari`, `__pgj_baca`, `byte_diterima`, `byte_terkirim`

## `linux.pengaturwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pengatur waktu milik kernel (timerfd); sekali bunyi

**API terdata (3):** `alarm_baru`, `alarm_setel`, `alarm_cek`

## `linux.penggerak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pgk_hitung`, `baris_penggerak`

## `linux.penghentianproses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** mengakhiri seluruh proses sekarang juga

**API terdata (1):** `akhiri_semua`

## `linux.pengirimperistiwa`

**Status:** `catalogued-pending`

**Deskripsi katalog:** penghitung peristiwa milik kernel (eventfd)

**API terdata (3):** `peristiwa_baru`, `kirim_peristiwa`, `ambil_peristiwa`

## `linux.pengolahgrafis`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (1):** `ada_pengolah_grafis_linux`

## `linux.pengunci`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kunci berkas antar program (fd dari buka_fd atau sistem openat). 0 = berhasil

**API terdata (3):** `kunci_berkas`, `coba_kunci_berkas`, `buka_kunci_berkas`

## `linux.penguncian`

**Status:** `catalogued-pending`

**Deskripsi katalog:** membangunkan yang menunggu di alamat (futex); hasil = banyaknya yang dibangunkan

**API terdata (1):** `bangunkan_penunggu`

## `linux.penguncianmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** tahan halaman di RAM supaya tidak dipindah ke swap; alamat kelipatan halaman

**API terdata (2):** `kunci_memori`, `buka_kunci_memori`

## `linux.penjadwal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** beri giliran ke proses lain

**API terdata (2):** `beri_giliran`, `kebijakan_jadwal`

## `linux.penyaringpanggilan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pyp_status`, `mode_penyaring_panggilan`

## `linux.perangkat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__prk_isi`, `banyak_kelas_perangkat`

## `linux.perangkatacak`

**Status:** `catalogued-pending`

**Deskripsi katalog:** satu byte dari /dev/urandom, -1 kalau gagal

**API terdata (1):** `byte_perangkat_acak`

## `linux.perangkatblok`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `adalah_perangkat_blok`

## `linux.perangkatkarakter`

**Status:** `catalogued-pending`

**Deskripsi katalog:** 1 kalau jalur itu perangkat karakter seperti /dev/null

**API terdata (1):** `adalah_perangkat_karakter`

## `linux.perangkatmanusia`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pmn_isi`, `banyak_hidraw`

## `linux.perangkatmaya`

**Status:** `catalogued-pending`

**Deskripsi katalog:** /dev/zero dan /dev/null

**API terdata (3):** `__buka_dev`, `buka_nol`, `buka_hampa`

## `linux.peristiwamasukan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__prm_isi`, `banyak_perangkat_masukan`

## `linux.perlindunganhalaman`

**Status:** `catalogued-pending`

**Deskripsi katalog:** alamat kelipatan halaman; 0 = berhasil

**API terdata (2):** `jadikan_baca_saja`, `jadikan_baca_tulis`

## `linux.perpindahankonteks`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__pkn_status`, `pindah_konteks_sukarela`, `pindah_konteks_paksa`

## `linux.pertukaranmemori`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__info_tukar`, `tukar_total_kb`, `tukar_bebas_kb`

## `linux.perutean`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__prt_hitung`, `baris_rute`

## `linux.pipa`

**Status:** `catalogued-pending`

**Deskripsi katalog:** wadah minimal 8 byte; sesudah berhasil berisi dua nomor berkas

**API terdata (3):** `buat_pipa`, `ujung_baca`, `ujung_tulis`

## `linux.pipabernama`

**Status:** `catalogued-pending`

**Deskripsi katalog:** pipa yang punya nama di sistem berkas; 0 = berhasil

**API terdata (1):** `buat_pipa_bernama`

## `linux.pohonperangkat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__pph_baris`, `model_perangkat`

## `linux.prioritas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nilai nice: -20 paling didahulukan, 19 paling santai

**API terdata (2):** `prioritas`, `atur_prioritas`

## `linux.proses`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor 0 hanya memeriksa apakah proses ada

**API terdata (5):** `id_proses`, `id_induk`, `id_pengguna`, `kirim_sinyal`, `keluar`

## `linux.prosesor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jumlah inti yang boleh dipakai program ini

**API terdata (1):** `jumlah_prosesor`

## `linux.relokasibiner`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menambal angka pada program yang sudah ada di memori (cara ARM64)

**API terdata (5):** `__rlk_baca32`, `__rlk_tulis32`, `relokasi_relatif`, `relokasi_lompat`, `kata_instruksi`

## `linux.ruangalamat`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (1):** `jumlah_wilayah_memori`

## `linux.ruanginti`

**Status:** `catalogued-pending`

**Deskripsi katalog:** angka pengaturan inti dari /proc/sys/kernel; -1 kalau ditutup sistem

**API terdata (3):** `__rgi_angka`, `nomor_proses_tertinggi`, `utas_terbanyak`

## `linux.ruangnama`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor namespace proses ini, 0 kalau tidak boleh dibaca

**API terdata (3):** `__nomor_ruang`, `ruang_nama_proses`, `ruang_nama_jaringan`

## `linux.ruangpengguna`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `id_grup`, `id_pengguna_efektif`, `id_grup_efektif`

## `linux.ruangpenyimpanan`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__info_penyimpanan`, `total_kb`, `kosong_kb`

## `linux.semafor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** semafor penghitung: turun gagal (0) kalau sudah habis, tidak menunggu

**API terdata (3):** `semafor_baru`, `semafor_naik`, `semafor_turun`

## `linux.simpulberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** nomor inode dan jumlah tautan sebuah berkas

**API terdata (3):** `__stat_simpul`, `nomor_simpul`, `jumlah_tautan`

## `linux.singgahanprosesor`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (4):** `__sgp_angka`, `__sgp_baris`, `tingkat_singgahan_nol`, `ukuran_singgahan_nol`

## `linux.sinyal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** menahan sinyal supaya tidak langsung diantar; bit ke (nomor - 1)

**API terdata (4):** `__atur_tahan`, `tahan_sinyal`, `lepas_sinyal`, `sinyal_tertunda`

## `linux.sinyalwaktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `pasang_alarm`, `sisa_alarm`

## `linux.sistemberkas`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `ganti_nama`, `pangkas_berkas`, `sinkron_semua`

## `linux.soket`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hasil mentah kernel; domain 2 = IPv4, jenis 1 = TCP, 2 = UDP

**API terdata (6):** `buat_soket`, `ikat_soket`, `dengarkan_soket`, `terima_soket`, `hubungkan_soket`, `tutup_soket`

## `linux.suara`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (3):** `__sra_hitung`, `ada_suara_linux`, `baris_kartu_suara`

## `linux.tabelhalaman`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hitungan alamat untuk halaman 4096 byte

**API terdata (3):** `nomor_halaman`, `geser_halaman`, `indeks_tabel`

## `linux.tcp`

**Status:** `catalogued-pending`

**Deskripsi katalog:** port yang dipakai soket (berguna sesudah mengikat port 0)

**API terdata (5):** `__tcp_alamat`, `tcp_port`, `tcp_dengar`, `tcp_sambung`, `tcp_terima`

## `linux.termal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (4):** `__trm_angka`, `__trm_baris`, `suhu_zona_nol`, `jenis_zona_nol`

## `linux.terminal`

**Status:** `catalogued-pending`

**Deskripsi katalog:** kirim ESC [ 2 J ESC [ H

**API terdata (4):** `__ukuran_layar`, `tinggi_terminal`, `lebar_terminal`, `bersihkan_layar`

## `linux.terminalsemu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** buka pasangan terminal semu sisi induk; kurang dari 0 kalau tidak diizinkan

**API terdata (1):** `buka_terminal_semu`

## `linux.titikmasuk`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (2):** `__aux_masuk`, `alamat_masuk`

## `linux.udp`

**Status:** `catalogued-pending`

**Deskripsi katalog:** port yang dipakai soket (berguna sesudah mengikat port 0)

**API terdata (5):** `__udp_alamat`, `udp_port`, `udp_ikat`, `udp_kirim`, `udp_terima`

## `linux.usb`

**Status:** `catalogued-pending`

**Deskripsi katalog:** hanya membaca; -1 atau teks kosong kalau sistem tidak mengizinkan

**API terdata (2):** `__usl_isi`, `banyak_perangkat_usb`

## `linux.versi`

**Status:** `catalogued-pending`

**Deskripsi katalog:** —

**API terdata (3):** `__angka_versi`, `versi_utama`, `versi_minor`

## `linux.waktu`

**Status:** `catalogued-pending`

**Deskripsi katalog:** jenis jam: 0 jam dunia, 1 jam monoton

**API terdata (2):** `jam_kernel`, `tidur_nano`
