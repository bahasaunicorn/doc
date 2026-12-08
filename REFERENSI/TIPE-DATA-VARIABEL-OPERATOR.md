# Tipe Data, Variabel, dan Operator

## 1. Variabel dan konstanta

~~~un
program "Variabel"
    buat hitungan = 10
    ubah hitungan = hitungan + 2
    tetap BATAS = 100
    cetak hitungan
    cetak BATAS
selesai
~~~

Gunakan **buat** ketika nama diperkenalkan. Gunakan **ubah** untuk menetapkan ulang variabel yang sudah ada. Konstanta **tetap** tidak boleh diubah setelah dideklarasikan.

## 2. Tipe eksplisit

~~~un
teks nama = "Rasya"
desimal harga = 12.5
desimal[] nilai = larik_desimal(3)
~~~

- **teks** menyimpan teks.
- **desimal** menyatakan nilai desimal.
- **desimal[]** menyatakan larik desimal pada kontrak sintaks.
- Nilai angka tanpa titik dapat diproses sebagai bilangan bulat pada jalur yang mendukungnya.

Pustaka teks pada dokumentasi sumber menghitung panjang berdasarkan byte UTF-8 untuk beberapa API. Panjang byte tidak selalu sama dengan jumlah karakter yang terlihat.

## 3. Nilai boolean

Kata **benar** dan **salah** dipakai untuk literal boolean pada sintaks seed/parser. Hasil perbandingan pada kontrak sintaks produksi dijelaskan sebagai nilai 1 atau 0. Periksa versi runtime saat mengandalkan konversi atau truthiness tertentu.

~~~un
buat aktif = benar
jika aktif
    cetak "Aktif"
tutup jika
~~~

## 4. Operator aritmetika

| Operator | Fungsi |
|---|---|
| + | Penjumlahan; juga dapat dipakai untuk penggabungan teks pada jalur yang mendukungnya |
| - | Pengurangan |
| * | Perkalian |
| / | Pembagian |
| % | Sisa bagi pada jalur ekspresi yang mendukung operator ini |

Pembagian dengan nol menghasilkan galat runtime. Jangan bergantung pada hasil operasi di luar rentang nilai yang didukung.

## 5. Operator perbandingan berbentuk kata

| Bentuk | Makna |
|---|---|
| lebih dari | Lebih besar |
| kurang dari | Lebih kecil |
| sama dengan | Sama |
| bukan | Negasi atau tidak sama, sesuai posisi sintaks |

~~~un
jika umur lebih dari 17
    cetak "Di atas 17"
tutup jika
~~~

## 6. Logika

Operator logika menggunakan kata:

- **dan**
- **atau**
- **bukan**

Dokumen sintaks sumber menyatakan bahwa **dan** dievaluasi lebih dahulu daripada **atau**. Gunakan tanda kurung untuk memperjelas ekspresi yang kompleks. Evaluasi sisi kanan dapat dilewati jika hasil sudah dapat ditentukan dari sisi kiri.

## 7. Operator bit

Operator bit berbentuk kata:

- **bitdan**
- **bitatau**
- **bitxor**
- **geserkiri**
- **geserkanan**

## 8. Konversi angka

~~~un
buat nilai = 3.14
buat bulat = jadi_bulat(nilai)
buat pecahan = jadi_desimal(bulat)
~~~

Pustaka matematika desimal memuat fungsi seperti akar, eksponensial, logaritma, sinus, kosinus, tanh, dan sigmoid. API tersebut harus diimpor dari modul yang benar dan status implementasinya harus diperiksa.

## 9. Prioritas dan tanda kurung

Gunakan tanda kurung ketika ekspresi mencampur aritmetika, perbandingan, logika, atau operasi bit. Jangan mengandalkan urutan evaluasi yang tidak didokumentasikan.

~~~un
buat total = (harga * jumlah) + biaya
buat sah = (umur lebih dari 17) dan (izin sama dengan 1)
~~~

## 10. Nilai bersama dan konkurensi

Kata **bersama** menyatakan maksud penggunaan lintas utas dalam kontrak sintaks. Itu tidak membuat operasi penulisan menjadi atomik. Gunakan primitif sinkronisasi dan pustaka yang benar-benar tersedia untuk target. Dukungan utas, atomik, dan asinkron harus dilihat dari status modul dan runtime, bukan hanya dari keberadaan deklarasi sintaks.

## 11. Validasi tipe

Semantic analyzer bootstrap produksi memiliki pemeriksaan dasar untuk deklarasi, assignment, parameter, argumen fungsi, dan hasil fungsi pada tipe tertentu. Semantic seed juga mempunyai batasan dan cakupan yang berbeda. Jangan menganggap keseluruhan sistem tipe modern telah selesai hanya karena deklarasi tipe dapat ditulis.
