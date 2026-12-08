# Keamanan, Batas Runtime, dan Diagnostik

## 1. Prinsip keamanan

Compiler dan runtime harus gagal secara terkendali ketika menerima masukan yang tidak sah, operasi yang tidak didukung, atau permintaan sumber daya yang melampaui batas.

Jangan menambahkan API keamanan semu atau menyamarkan operasi yang gagal.

## 2. Pemeriksaan yang terdokumentasi

Dokumen arsitektur dan runtime bootstrap mencatat beberapa pengaman:

- pemeriksaan batas indeks larik;
- galat pembagian dengan nol;
- batas ukuran larik dan jumlah iterasi;
- pemeriksaan opcode dan metadata sebelum eksekusi CFIR seed;
- pemeriksaan stack, program counter, target jump, dan call-frame;
- batas langkah eksekusi pada VM seed;
- penolakan impor pustaka yang belum dipindahkan;
- penolakan fitur backend native di luar subsetnya.

Nilai batas dapat berbeda antara runtime produksi, VM seed, dan Native CFIR Runner.

## 3. Pustaka belum tersedia

Registry pustaka membedakan modul yang dikenal dan modul yang diimplementasikan. Jika modul dikenal tetapi belum dipindahkan ke runtime, loader menolak impor. Tujuannya mencegah program tampak berhasil dengan fungsi placeholder yang tidak mempunyai perilaku sebenarnya.

## 4. Operasi memori dan sistem

Operasi tingkat rendah seperti **muat8**, **muat64**, **simpan8**, **simpan64**, dan **sistem** perlu digunakan dengan hati-hati.

Alamat tidak sah, argumen yang salah, atau hak akses yang tidak sesuai dapat menghentikan program. Utamakan API tingkat tinggi yang memiliki pemeriksaan batas.

## 5. Kapabilitas Host ABI

Host ABI v3 menggunakan operation ID dan capability mask untuk mengendalikan operasi host. Adapter C memeriksa capability mask yang diberikan kepadanya.

Namun dokumentasi adapter menyatakan belum tersedia filesystem sandbox/root confinement penuh. Normalisasi jalur pada **fs.absolute_path** bersifat leksikal dan tidak menyelesaikan symbolic link. Oleh karena itu, capability check belum boleh dipasarkan sebagai isolasi filesystem lengkap.

## 6. Pengelolaan rahasia

Jangan menyimpan token, kata sandi, kunci privat, kunci penandatanganan, atau credential di source, fixture, dokumentasi publik, log, maupun commit. Gunakan penyimpanan rahasia yang sesuai dengan lingkungan build.

Contoh dokumentasi harus memakai nilai fiktif yang tidak dapat digunakan untuk mengakses sistem nyata.

## 7. Diagnostik dan penolakan

Pesan diagnostik yang baik harus menjelaskan:

- berkas dan posisi sumber jika tersedia;
- operasi atau konstruksi yang ditolak;
- alasan penolakan;
- batasan implementasi yang relevan;
- tindakan koreksi yang aman.

Jangan melakukan fallback diam-diam ke backend atau runtime yang berbeda ketika pengguna memilih mode eksekusi tertentu.

## 8. Pelaporan kerentanan

Laporan keamanan sebaiknya berisi ringkasan, versi/commit terdampak, prasyarat, langkah reproduksi, dampak, bukti, dan mitigasi yang disarankan. Jangan memublikasikan rahasia atau payload eksploitasi aktif sebelum pemilik proyek meninjau dampaknya.
