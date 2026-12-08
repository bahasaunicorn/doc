# Kendali Alur dan Fungsi

## 1. Percabangan

~~~un
program "Pilihan"
    buat skor = 82

    jika skor lebih dari 90
        cetak "A"
    lainnya jika skor lebih dari 75
        cetak "B"
    lainnya
        cetak "Perlu latihan"
    tutup jika
selesai
~~~

Kata kunci:

- **jika** membuka cabang.
- **lainnya jika** menguji kondisi alternatif.
- **lainnya** menjalankan cabang terakhir.
- **tutup jika** menutup seluruh rangkaian percabangan.

Tidak memakai titik dua pada kepala blok.

## 2. Perulangan kondisi

~~~un
buat angka = 0
selama angka kurang dari 5
    cetak angka
    ubah angka = angka + 1
tutup selama
~~~

Blok **selama** terus berjalan selama kondisi benar. Pastikan nilai yang mengendalikan kondisi berubah agar program tidak terjebak dalam perulangan tanpa akhir.

## 3. Perulangan rentang

~~~un
ulang i dari 1 sampai 10
    cetak i
tutup
~~~

Menurut kontrak sintaks sumber, batas awal dan akhir dihitung sekali dan nilai akhir ikut dijalankan. Dukungan perulangan rentang pada pipeline seed/VM dapat berbeda dari runtime produksi; periksa batas implementasi versi yang digunakan.

## 4. Mengubah alur perulangan

- **berhenti** keluar dari perulangan terdalam.
- **lanjut** melewati sisa tubuh perulangan saat ini dan melanjutkan putaran berikutnya.

Keduanya hanya sah di dalam konteks perulangan.

## 5. Fungsi

~~~un
program "Fungsi"
    fungsi tambah(a, b)
        kembalikan a + b
    tutup fungsi

    buat hasil = tambah(2, 3)
    cetak hasil
selesai
~~~

Fungsi dideklarasikan di luar blok lain. Parameter dipisahkan koma. **kembalikan** mengembalikan hasil dari fungsi. Jumlah parameter maksimum pada kontrak sintaks saat ini adalah delapan.

Fungsi tanpa pernyataan **kembalikan** memiliki hasil bawaan sesuai kontrak runtime sumber; pada snapshot sintaks yang diaudit, hasil tersebut dinyatakan sebagai 0.

## 6. Fungsi bertipe

~~~un
fungsi teks salam(teks nama)
    kembalikan "Halo " + nama
tutup fungsi

fungsi desimal dua_kali(desimal nilai)
    kembalikan nilai * 2.0
tutup fungsi
~~~

Tipe hasil ditulis sebelum nama fungsi. Tipe parameter ditulis sebelum nama parameter. Semantic analyzer memeriksa kecocokan signature pada cakupan yang sudah diimplementasikan.

## 7. Deklarasi bakal

~~~un
bakal tambah(a, b)
~~~

**bakal** memperkenalkan deklarasi awal fungsi/prototipe. Definisi fungsi yang sesuai tetap harus tersedia. Jumlah dan tipe parameter pada kontrak fungsi harus sesuai antara prototipe dan definisi.

## 8. Fungsi sebagai nilai

~~~un
program "Fungsi sebagai nilai"
    fungsi tambah(a, b)
        kembalikan a + b
    tutup fungsi

    buat kerja = ambil_fungsi tambah
    buat hasil = jalankan kerja(2, 3)
    cetak hasil
selesai
~~~

Batasan pada dokumentasi sumber: tidak semua fungsi bawaan compiler atau fungsi dengan parameter/hasil teks dapat diambil sebagai nilai. Dukungan aktual bergantung pada lowering dan runtime.

## 9. Menjalankan fungsi pada utas

Contoh sintaks yang dicatat dalam referensi:

~~~un
#masukan <standar.utas>
program "Utas"
    fungsi kerja(bekal)
        kembalikan bekal * 2
    tutup fungsi

    buat u = utas_baru(ambil_fungsi kerja, 21)
    buat hasil = utas_tunggu(u)
    cetak hasil
selesai
~~~

Contoh tersebut menjelaskan bentuk API yang dicatat, bukan jaminan bahwa modul utas telah tersedia pada semua build. Periksa manifest modul dan platform target sebelum menggunakannya.

## 10. Praktik baik

1. Buat fungsi dengan satu tanggung jawab yang jelas.
2. Validasi argumen sebelum melakukan operasi berisiko.
3. Kembalikan nilai yang konsisten.
4. Hindari efek samping global yang tidak perlu.
5. Uji jalur hasil normal dan jalur galat.
