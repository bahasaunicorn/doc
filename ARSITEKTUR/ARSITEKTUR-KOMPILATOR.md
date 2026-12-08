# Arsitektur Kompilator VieUnicorn 26

## 1. Gambaran jalur produksi pada bootstrap

Snapshot compiler sumber memakai alur berikut:

~~~text
berkas sumber .un
       |
       v
loader sumber dan #masukan
       |
       v
lexer dan token
       |
       v
parser
       |
       v
AST / Program
       |
       v
analisis semantik
       |
       +-------------------------------+
       |                               |
       v                               v
serialisasi artefak .uobj        runtime bootstrap
       |                               |
       v                               v
berkas IR portabel                 eksekusi program
~~~

Pada jalur **build-native**, AST yang lolos pemeriksaan diteruskan ke emitter ELF Linux tahap awal. Jalur tersebut tidak setara dengan backend bahasa penuh.

## 2. Komponen sumber

| Lokasi | Tanggung jawab |
|---|---|
| cmd/unicorn26 | CLI compiler dan runtime |
| internal/frontend | token, lexer, parser, AST, diagnostik, analisis semantik |
| internal/loader | pemuatan sumber dan pustaka |
| internal/ir | format artefak IR produksi |
| internal/runtime | eksekusi program, nilai, variabel, fungsi, kontrol alur |
| internal/stdlib | registry modul runtime |
| internal/targets | daftar target OS/arsitektur bootstrap |
| internal/native | pembentukan ELF Linux untuk subset bahasa |
| bibit | implementasi lexer, parser, semantic, dan IR seed dalam VieUnicorn |
| pustaka | modul dan manifest katalog |
| native/cfir | runner CFIR mandiri C11 |
| native/hostabi | adapter operasi host C11 |
| testdata | fixture pengujian |
| docs | dokumentasi desain dan implementasi di repositori sumber |

## 3. Jalur compiler produksi Go

CLI memanggil fungsi pemuatan sumber, parser, dan analisis semantik. Untuk membangun IR, compiler membuat artefak melalui paket internal IR dan menulisnya ke berkas. Perintah **run** dapat menerima sumber langsung atau membaca artefak **.uobj**.

Go adalah bahasa bootstrap yang benar-benar mengendalikan jalur produksi pada baseline CLI B27. Keberadaan file seed VieUnicorn tidak berarti jalur produksi sudah sepenuhnya berpindah ke VieUnicorn.

## 4. Jalur seed yang ditulis dalam VieUnicorn

Direktori **bibit/** berisi komponen tahap migrasi:

- lexer dan parser seed;
- semantic analyzer seed;
- penulis dan pembaca seed IR;
- verifikasi node dan graph;
- transformasi overlay;
- lowering menuju VIR-0;
- pembentukan CFG-0 dan CFIR-0;
- tagged value, VM seed, dan function runtime;
- dukungan objek serta larik;
- driver compiler seed, source loader, dan artefak CFIR pada checkpoint B28.

Pipeline seed berkembang terpisah dari frontend, IR, dan runtime produksi. Perbedaan itu harus dipertahankan pada dokumentasi dan pengujian.

## 5. Native CFIR Runner

Runner C11 adalah executable mandiri untuk membaca, memverifikasi, dan menjalankan subset artefak seed CFIR. Runner tidak menautkan Go pada fase eksekusinya. Namun, jalur pembuatan artefak compiler dan runner native masih merupakan tahap terpisah.

README runner menyebut versi runner v5. Dokumentasi migrasi sumber juga memakai label Stage 1 dan riwayat v2. Label tersebut tidak boleh disamakan dengan versi CLI bootstrap B27 atau versi bahasa 26.

## 6. Batas arsitektur yang harus jelas

- Compiler bootstrap/VM host bukan backend native penuh.
- IR portabel bukan kode mesin CPU.
- Binary compiler Android bukan otomatis binary native hasil kompilasi program pengguna.
- Native ELF emitter dan Native CFIR Runner adalah dua jalur berbeda.
- Native Host ABI C belum terbukti menjadi adapter yang dipakai VM seed VieUnicorn.
- Self-hosting memerlukan compiler VieUnicorn membangun ulang compiler VieUnicorn tanpa ketergantungan tahap produksi pada Go.

## 7. Sumber implementasi

- [Repositori sumber](https://github.com/bahasaunicorn/unicorn)
- [Arsitektur pada sumber](https://github.com/bahasaunicorn/unicorn/blob/main/docs/ARSITEKTUR.md)
- [Migrasi Go menuju self-hosting](https://github.com/bahasaunicorn/unicorn/blob/main/docs/MIGRASI-GO.md)
- [Pohon direktori seed](https://github.com/bahasaunicorn/unicorn/tree/main/bibit)
