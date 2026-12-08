# Format IR dan Aliran Seed

VieUnicorn memiliki beberapa format dan representasi yang namanya mirip tetapi mempunyai tujuan berbeda. Jangan menukar ekstensi atau menganggap setiap format dapat dijalankan oleh setiap runtime.

## 1. Artefak produksi .uobj

Format produksi pada bootstrap sumber adalah **UNICORN26-IR 0.1.0**. Artefak dibuat oleh perintah:

~~~sh
unicorn26 build program.un -o program.uobj
~~~

Artefak ini menyimpan representasi program yang dipakai jalur IR dan VM produksi bootstrap. Program dijalankan melalui:

~~~sh
unicorn26 run program.uobj
~~~

**.uobj** adalah IR portabel, bukan executable mandiri untuk CPU tertentu. Perangkat tujuan memerlukan VM yang cocok dan dukungan runtime yang sesuai.

## 2. Seed IR .uir

Seed IR memakai identitas **UNICORN26-SEED-IR**, versi **0.1.0**, skema **flat-ast-v1**.

Karakteristik yang terdokumentasi:

- serialisasi AST datar seed;
- metadata sumber dan target;
- jumlah node pernyataan dan ekspresi;
- lokasi token;
- referensi anak berdasarkan indeks;
- hash DJB2 untuk identifikasi ringan.

Hash DJB2 bukan hash keamanan atau checksum kriptografis.

**.uir** bukan **.uobj**. Parser produksi dan perintah **unicorn26 run** pada baseline tidak menerima **.uir** sebagai artefak produksi.

## 3. VIR-0

VIR-0 adalah Virtual Instruction Stream seed berbasis stack yang dihasilkan melalui proses lowering setelah AST lolos verifikasi.

Tahap ini membawa informasi opcode, operand, immediate, sumber AST/token, dan metadata stack. Verifier memeriksa konsistensi instruksi, referensi, kepemilikan sumber, rentang pernyataan, serta stack.

VIR-0 merupakan bentuk perantara seed; jangan menyebutnya bytecode final atau kode mesin.

## 4. CFG-0

CFG-0 membentuk Control Flow Graph dari pernyataan dan instruksi seed.

Elemen utamanya:

- blok ENTRY dan EXIT;
- basic block untuk pernyataan;
- edge aliran normal;
- edge kondisi benar/salah;
- edge loop;
- edge berhenti dan lanjut.

CFG-0 memakai identitas blok dan relasi alur kontrol. Tahap ini belum menjadi alamat instruksi mesin.

## 5. CFIR-0 dan CFIR-1

CFIR adalah stream seed yang menggabungkan alur kontrol dan penyelesaian target jump.

- CFIR-0 membentuk stream instruksi dan menyelesaikan relocation branch ke indeks instruksi CFIR.
- CFIR-1 memperluas model fungsi, descriptor, rentang body fungsi, pemanggilan bernama, dan call-frame.

Target relocation yang terdokumentasi berupa **indeks instruksi CFIR**, bukan alamat byte atau alamat memori mesin.

## 6. Artefak .ucfir

Checkpoint B28 mencatat writer/reader untuk format **UNICORN26-SEED-CFIR 1.2.0** dengan ekstensi **.ucfir**.

Artefak ini ditujukan untuk runner CFIR yang memahami versi dan kontrak tersebut. Artefak harus diverifikasi sebelum dijalankan. Metadata kemampuan host merupakan bagian dari kontrak eksekusi.

Native CFIR Runner C11 didokumentasikan sebagai runner mandiri untuk subset format CFIR 1.2.0. Jangan menggunakan runner yang versinya tidak cocok dengan format artefak.

## 7. Native CFIR Runner dan Host ABI

Runner C11 v5 mendukung subset nilai bertag, operasi angka dan teks, larik, objek, fungsi bernama, pemanggilan bertingkat, rekursi, percabangan, output, Host ABI, serta batas sumber daya.

Native Host ABI adapter v3 mendokumentasikan operasi host-effectful:

| Kelompok | Operasi |
|---|---|
| I/O | io.print_line, io.write, io.newline, io.read_text |
| Berkas | fs.read_text, fs.write_text, fs.append_text, fs.file_size, fs.remove_file, fs.absolute_path |
| Argumen proses | process.arg_count, process.arg_at |
| Waktu | time.unix_seconds |

Adapter C memeriksa capability mask yang diterimanya. Dokumentasinya menyatakan belum ada pembatasan root/filesystem sandbox penuh. Normalisasi jalur absolut yang tersedia bersifat leksikal dan tidak menyelesaikan symbolic link.

## 8. Jalur eksekusi bukan satu jalur tunggal

~~~text
jalur produksi bootstrap:
.un -> Go frontend -> .uobj -> Go VM

jalur seed:
.un -> seed lexer/parser/semantic -> .uir
   -> VIR-0 -> CFG-0 -> CFIR-0/1 -> .ucfir

jalur native tahap awal:
.un -> Go frontend -> ELF Linux subset cetak literal

jalur runner mandiri:
.ucfir -> Native CFIR Runner C11 -> eksekusi subset CFIR
~~~

Keempat jalur di atas tidak boleh digabung dalam klaim fitur. Setiap integrasi baru harus menyebut input, komponen pembuat artefak, runtime pemakai, versi format, dan bukti pengujian.

## 9. Batas interoperabilitas

- **.uobj** tidak sama dengan **.uir**.
- **.uir** tidak sama dengan **.ucfir**.
- VIR-0 dan CFG-0 adalah representasi perantara, bukan format distribusi aplikasi.
- **.ucfir** hanya dapat dijalankan oleh runtime yang mendukung versi dan opcode yang sesuai.
- Backend ELF **build-native** tidak menghasilkan **.ucfir**.
