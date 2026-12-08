# Pustaka Standar dan Katalog Modul

## 1. Status katalog

Manifest pustaka pada repositori sumber mencatat **441 modul**:

| Status manifest | Jumlah | Makna |
|---|---:|---|
| runtime-partial | 22 | Sebagian API memiliki implementasi runtime |
| catalogued-pending | 419 | Nama dan metadata tercatat, implementasi belum dipindahkan/tersedia |
| **Jumlah** | **441** | Seluruh modul yang tercatat pada manifest snapshot |

Status tersebut dibaca dari **pustaka/manifest.json** di repositori sumber. Angka ini merupakan hitungan snapshot, bukan janji bahwa semua modul telah dapat diimpor.

## 2. Modul dengan runtime parsial

Registry compiler pada snapshot yang diaudit mencatat 22 modul berikut:

1. standar.aljabar
2. standar.antrean
3. standar.argumen
4. standar.aritmetika
5. standar.bahasa
6. standar.berkas
7. standar.bilangan
8. standar.bit
9. standar.direktori
10. standar.formatteks
11. standar.geometri
12. standar.hash
13. standar.larik
14. standar.layar
15. standar.lingkungan
16. standar.mengambang
17. standar.peta
18. standar.pola
19. standar.statistika
20. standar.teks
21. standar.tumpukan
22. standar.waktu

Kata **parsial** penting: tidak berarti seluruh fungsi yang terdaftar dalam modul telah tersedia atau semua operasi telah memiliki perilaku final.

## 3. Cara memuat modul

~~~un
#masukan <standar.layar>
#masukan <standar.teks>

program "Modul"
    standar.layar cetak("Halo")
selesai
~~~

Untuk modul proyek, gunakan jalur berkas:

~~~un
#masukan "modul/perhitungan.un"
~~~

Loader memeriksa modul dan berkas yang dimuat. Jika modul katalog belum diporting, compiler seharusnya menolak pemuatan agar tidak menghasilkan fungsi tiruan.

## 4. Modul yang menunggu porting

Katalog juga mencakup kelompok fitur yang luas: algoritma, keamanan, teks, data, berkas, jaringan, proses, sistem operasi, perangkat, grafis, audio, platform, dan lain-lain. Nama modul serta fungsi yang tercatat ada di:

- [Manifest pustaka JSON](https://github.com/bahasaunicorn/unicorn/blob/main/pustaka/manifest.json)
- [Dokumentasi katalog sumber](https://github.com/bahasaunicorn/unicorn/blob/main/docs/PUSTAKA.md)
- [Direktori pustaka sumber](https://github.com/bahasaunicorn/unicorn/tree/main/pustaka)

## 5. Cara memeriksa modul

~~~sh
unicorn26 modules
~~~

Perintah tersebut menampilkan modul runtime parsial pada registry compiler. Untuk melihat seluruh 441 entri, buka manifest sumber. Jangan menggunakan daftar parsial CLI sebagai hitungan katalog penuh.

## 6. Status yang benar

Gunakan tiga kategori dokumentasi:

- **Tersedia:** API yang benar-benar dapat dipanggil pada build dan target terkait.
- **Parsial:** beberapa API tersedia, tetapi kelengkapan modul belum dipastikan.
- **Terdata / menunggu porting:** nama atau API sudah dicatat, tetapi impor runtime belum boleh dianggap berfungsi.

Status hanya boleh dinaikkan setelah implementasi dan pengujian seluruh API dalam lingkup yang dinyatakan selesai.


## 7. Katalog lengkap per ruang nama

Katalog per ruang nama menampilkan seluruh modul dan metadata API yang tercatat pada manifest sumber:

- [Katalog standar](KATALOG-STANDAR.md) — 226 modul.
- [Katalog Linux](KATALOG-LINUX.md) — 132 modul.
- [Katalog platform](KATALOG-PLATFORM.md) — 83 modul.

Jumlah total: **441 modul**. Rincian fungsi merupakan inventaris API yang tercatat, bukan pernyataan bahwa semuanya telah tersedia di runtime. Periksa nilai status setiap modul sebelum menggunakannya.
