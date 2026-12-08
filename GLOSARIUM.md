# Glosarium VieUnicorn 26

| Istilah | Arti |
|---|---|
| AST | Abstract Syntax Tree; struktur pohon yang mewakili sintaks sumber |
| Backend | Komponen yang mengubah representasi program menjadi bentuk eksekusi target |
| Bootstrap | Compiler awal yang dipakai untuk membangun tahap compiler berikutnya |
| CFIR | Compiler/Control Flow Intermediate Representation pada pipeline seed |
| CFG | Control Flow Graph; graf yang menggambarkan aliran kendali |
| Cross-build | Membangun binary untuk OS/arsitektur berbeda dari mesin build |
| ELF | Executable and Linkable Format yang digunakan pada sistem Linux/Unix tertentu |
| Frontend | Bagian compiler yang menangani sumber, token, sintaks, dan semantik |
| Host ABI | Kontrak antara runtime dan operasi host seperti I/O, berkas, proses, dan waktu |
| IR | Intermediate Representation; bentuk perantara program |
| Lexer | Pemecah sumber menjadi token |
| Loader | Komponen pemuat sumber dan pustaka |
| Native | Kode atau runtime yang berjalan sebagai executable untuk target terkait; istilah ini harus menyebut komponen dan cakupan |
| Opcode | Kode operasi pada instruction stream |
| Parser | Komponen yang membentuk struktur sintaks dari token |
| Relocation | Penyelesaian referensi target instruksi/cabang pada stream atau binary |
| Runtime | Komponen yang menjalankan program |
| Self-hosting | Compiler ditulis dalam bahasanya sendiri dan dapat membangun ulang dirinya |
| Semantic analyzer | Pemeriksa nama, scope, tipe, dan aturan makna program |
| Seed | Implementasi awal yang dipakai untuk memindahkan komponen compiler ke VieUnicorn |
| Tagged value | Nilai runtime yang mempunyai tag tipe dan payload |
| VM | Virtual Machine; mesin runtime yang mengeksekusi IR atau instruksi |
| VIR-0 | Virtual Instruction Stream seed berbasis stack |
| .un | Ekstensi source VieUnicorn pada baseline yang diaudit |
| .uobj | Artefak IR produksi bootstrap |
| .uir | Artefak seed IR datar untuk AST |
| .ucfir | Artefak seed CFIR pada checkpoint B28 |
| unicorn.vie | Nama manifest orkestrasi proyek yang ditetapkan dalam rancangan ekosistem |
| runtime-partial | Modul yang sebagian API-nya mempunyai implementasi runtime |
| catalogued-pending | Modul yang tercatat tetapi implementasinya belum tersedia pada runtime |
| built-and-ran-on-host | Binary dibangun dan dijalankan pada host yang dicatat |
| cross-built | Binary berhasil dibuat lintas kompilasi; belum otomatis diuji di target fisik |
