# Sintaks dan Struktur Program

Dokumen ini merangkum standar sintaks aktif **Gaya A** pada snapshot sumber yang diaudit.

## 1. Kerangka program

~~~un
program "Halo"
    cetak "Halo, dunia!"
selesai
~~~

- **program** membuka program.
- **selesai** menutup badan program.
- **akhir** dapat ditambahkan sebagai penanda akhir tambahan, tetapi tidak wajib pada Gaya A.
- Gunakan indentasi empat spasi untuk setiap tingkat blok.

## 2. Pernyataan per baris

Gaya A menggunakan baris baru sebagai pemisah pernyataan. Kepala blok tidak memakai titik dua dan pernyataan tidak diakhiri titik koma.

~~~un
program "Contoh"
    buat angka = 10
    ubah angka = angka + 5
    cetak angka
selesai
~~~

Sintaks lama masih diterima untuk kompatibilitas pada parser sumber, tetapi bukan standar untuk contoh dan kode baru.

## 3. Komentar

Komentar satu baris dimulai dengan tanda pagar:

~~~un
# Ini komentar
program "Komentar"
    cetak "Komentar tidak dieksekusi"
selesai
~~~

## 4. Memuat pustaka dan berkas

~~~un
#masukan <standar.layar>
#masukan <standar.teks>
#masukan "modul/perhitungan.un"
~~~

- Bentuk kurung sudut digunakan untuk nama modul bawaan.
- Bentuk kutip digunakan untuk jalur berkas proyek.
- Jalur berkas pada loader produksi dihitung dari direktori kerja compiler.
- **#arahan_sekali** dapat digunakan pada berkas yang dimuat untuk mencegah pemuatan berulang.

Tidak semua modul katalog otomatis dapat dimuat. Status runtime modul menentukan apakah impor diterima.

## 5. Keluaran

~~~un
program "Keluaran"
    cetak "Teks"
    cetak 25
selesai
~~~

Bentuk **cetak nilai** adalah pernyataan keluaran bawaan. Bentuk **cetak(nilai)** adalah panggilan nama fungsi. API modul harus menggunakan nama ruangnya, misalnya **standar.layar cetak("Halo")**.

## 6. Deklarasi nilai

~~~un
program "Deklarasi"
    buat umur = 17
    ubah umur = umur + 1
    tetap BATAS = 100
    bersama jumlah_pengunjung = 0
    cetak umur
selesai
~~~

- **buat** membuat variabel.
- **ubah** mengubah variabel yang telah ada.
- **tetap** membuat konstanta.
- **bersama** menyatakan nilai bersama yang dirancang untuk diakses lintas utas; operasi tulis bersama tetap memerlukan sinkronisasi yang benar.

## 7. Tipe eksplisit

Tipe diletakkan sebelum nama:

~~~un
teks nama = "VieUnicorn"
desimal luas = 3.14
desimal[] ukuran = larik_desimal(4)
~~~

Tipe yang disebut jelas dalam kontrak sintaks mencakup **teks**, **desimal**, dan **desimal[]**. Kemampuan tiap tipe tetap mengikuti dukungan parser, semantic analyzer, dan runtime.

## 8. Penamaan

Konvensi yang disarankan:

- Variabel dan fungsi memakai **snake_case**.
- Konstanta memakai **HURUF_BESAR**.
- Nama harus menjelaskan tujuan nilai atau operasi.
- Hindari nama yang bertabrakan dengan kata kunci.

## 9. Batas dan kompatibilitas

Dokumen sintaks sumber mencatat batas compiler seperti jumlah variabel lokal, fungsi, konstanta, dan kedalaman blok. Nilai tersebut dapat berubah antarbasis kode; gunakan source dan pengujian sesuai versi compiler yang dipakai.

Untuk rincian ekspresi, tipe, fungsi, dan struktur data, lanjutkan ke halaman referensi terkait.
