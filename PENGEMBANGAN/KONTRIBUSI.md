# Panduan Kontribusi VieUnicorn 26

## 1. Sebelum mengubah

1. Periksa status dan riwayat repositori.
2. Baca dokumentasi sintaks, arsitektur, bootstrap, dan status modul.
3. Tentukan apakah perubahan menyentuh bahasa publik, format IR, ABI, runtime, pustaka, atau distribusi.
4. Tentukan kriteria penerimaan dan risiko kompatibilitas.

## 2. Standar bahasa dan nama

- Gunakan Bahasa Indonesia untuk dokumentasi dan pesan pengguna.
- Gunakan nama berkas serta kontrol berbahasa Indonesia jika sesuai dengan konvensi proyek.
- Pertahankan nama teknis, ekstensi, protokol, dan format standar apabila penggantian akan merusak kompatibilitas.
- Contoh pengguna disimpan di **contoh/**.
- Fixture pengujian disimpan di **testdata/**.

## 3. Aturan implementasi

- Implementasikan fungsi nyata.
- Jangan membuat menu, status, API, atau keluaran yang hanya tampak bekerja.
- Jangan membuat stub yang mengembalikan nilai palsu untuk modul yang belum tersedia.
- Pertahankan kontrak sintaks dan format artefak.
- Periksa batas masukan, kapasitas, tipe, dan error path.
- Pisahkan API host dari operasi murni.
- Perbarui dokumentasi jika perilaku publik berubah.

## 4. Pengujian wajib

Pilih pengujian yang tepat, misalnya:

~~~sh
go test ./...
go vet ./...
make test
make examples
make build-native-runner
~~~

Tambahkan pengujian regresi untuk bug yang dapat direproduksi. Jalankan pengujian lintas target jika perubahan memengaruhi platform, ABI, binary, atau linker.

## 5. Tinjau perubahan

Sebelum commit:

- periksa diff;
- periksa berkas yang tidak sengaja berubah;
- periksa nama dan jalur berkas;
- tinjau kompatibilitas;
- pastikan tidak ada rahasia;
- pastikan dokumentasi sesuai perilaku yang diuji.

## 6. Isi laporan perubahan

Setiap usulan sebaiknya menjelaskan:

1. Masalah yang diselesaikan.
2. Perubahan perilaku atau API.
3. Berkas yang berubah.
4. Tes yang dijalankan.
5. Platform dan versi toolchain.
6. Hasil aktual.
7. Batasan atau pengujian yang belum dilakukan.

## 7. Perubahan berisiko tinggi

Perubahan sintaks publik, .uobj, .uir, .ucfir, Host ABI, manifest, loader, runtime, dan format distribusi memerlukan pemeriksaan kompatibilitas khusus. Jangan mengubah kontrak tersebut hanya untuk meluluskan satu tes.

## 8. Persetujuan dan rilis

Perubahan yang berdampak pada pengguna, distribusi, lisensi, atau rilis harus dapat ditinjau dan disetujui oleh pemilik proyek. CI yang lulus tidak otomatis berarti rilis telah dipublikasikan atau dipasang pada perangkat.
