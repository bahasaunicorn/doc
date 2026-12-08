# Larik, Objek, dan Penanganan Kegagalan

## 1. Membuat larik

~~~un
program "Larik"
    buat angka = larik(3)
    ubah angka[0] = 10
    ubah angka[1] = 20
    ubah angka[2] = 30
    cetak angka[1]
selesai
~~~

**larik(n)** membuat larik dengan jumlah elemen yang diminta. Referensi sintaks produksi mencatat ukuran elemen delapan byte untuk bentuk ini. **larik_desimal(n)** membuat larik desimal.

Indeks diperiksa saat program berjalan. Indeks di luar batas harus menghasilkan galat, bukan akses memori yang dibiarkan tanpa pemeriksaan.

## 2. Membaca dan mengubah elemen

~~~un
buat nilai = larik(2)
ubah nilai[0] = 7
ubah nilai[1] = 9
cetak nilai[0]
~~~

Snapshot seed B27 menambahkan assignment indeks larik melalui bentuk **ubah data[indeks] = nilai** dan bentuk assignment indeks langsung. Dukungan ini merupakan bagian pipeline seed, bukan bukti bahwa semua jalur runtime atau seluruh bentuk penugasan memiliki perilaku identik.

## 3. Larik desimal

~~~un
desimal[] pengukuran = larik_desimal(4)
~~~

Perhatikan bahwa sintaks dan runtime untuk larik umum maupun larik desimal memiliki kontrak tipe tersendiri. Validasi indeks dan tipe harus dilakukan sebelum memakai hasilnya.

## 4. Objek

~~~un
program "Objek"
    objek AplikasiA jenis="komunikasi" pesan="ya"
    objek AplikasiB jenis="komunikasi" pesan="ya" bayar="ya"

    jika AplikasiA serupa AplikasiB
        cetak 1
    tutup jika
selesai
~~~

Objek menampung pasangan nama sifat dan nilai. Operator perbandingan objek pada kontrak sintaks:

| Operator | Makna |
|---|---|
| serupa | Nilai sifat **jenis** sama; kedua objek harus memiliki sifat itu |
| hampir | Sedikitnya satu sifat dengan nilai sama |
| persis | Seluruh sifat dan nilai sama; urutan sifat tidak berpengaruh |

Snapshot seed B25 menambahkan tagged object value, arena properti, builder bertingkat, lookup properti, dan operasi perbandingan objek. Assignment properti belum didukung oleh Native CFIR Runner yang dijelaskan pada snapshot tersebut.

## 5. Penanganan kegagalan eksplisit

~~~un
program "Pemulihan"
    coba
        gagal 5
    kalau_gagal kode
        cetak kode
    tutup
selesai
~~~

- **coba** membuka blok yang diamati.
- **gagal angka** memicu alur kegagalan eksplisit.
- **kalau_gagal nama** menangkap kode pada blok penanganan.
- **tutup** menutup rangkaian tersebut.

Mekanisme ini hanya menangkap kegagalan eksplisit yang dikirim melalui **gagal**. Kesalahan bawaan seperti indeks larik di luar batas tidak otomatis ditangkap oleh blok **coba** menurut kontrak sintaks sumber.

## 6. Operasi memori tingkat rendah

Nama operasi yang dicatat:

- **muat8**
- **muat64**
- **simpan8**
- **simpan64**
- **sistem**

Operasi tersebut menyentuh kemampuan tingkat rendah. Alamat, ukuran, izin, dan argumen yang salah dapat menghentikan program atau merusak data. Jangan memakainya sebagai pengganti API berkas atau larik yang aman.

## 7. Batas Native CFIR Runner

Runner mandiri C11 pada snapshot yang diaudit mendukung nilai bertag, larik, objek, fungsi bernama, rekursi, percabangan, Host ABI, dan batas sumber daya pada subset CFIR. Namun:

- assignment properti objek belum tersedia;
- perbandingan objek pada runner memakai semantik referensi yang didokumentasikan, bukan deep compare rekursif seluruh isi nested reference;
- setiap opcode atau operasi yang belum didukung harus ditolak;
- kapabilitas host harus sesuai dengan kebutuhan artefak.

Lihat [Format IR dan aliran seed](../ARSITEKTUR/FORMAT-IR-DAN-ALIRAN-SEED.md) untuk pembedaan VM produksi, VM seed, dan runner native.
