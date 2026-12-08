# Dukungan Platform dan Target

## 1. Arti target

Perintah **unicorn26 targets** menampilkan kombinasi OS/arsitektur untuk compiler bootstrap dan VM host yang dapat dibangun dengan toolchain terkait. Daftar target ini bukan daftar backend native program pengguna.

Status target dalam registry:

- **built-and-ran-on-host:** dibangun dan dijalankan pada host yang dicatat.
- **cross-built:** binary pernah dibuat lintas kompilasi; eksekusi pada perangkat fisik belum otomatis dibuktikan.
- **go-toolchain-listed:** target tercatat pada toolchain, belum dinyatakan dibangun dalam snapshot.
- **requires-android-ndk:** membutuhkan Android NDK dan external linker.
- **portable:** label artefak IR portabel, bukan OS/CPU.

## 2. Target pada registry sumber

| ID | Sistem/arsitektur | Status pada registry |
|---|---|---|
| linux-x86_64 | Linux x86-64 | built-and-ran-on-host |
| linux-arm64 | Linux ARM64 | cross-built |
| linux-386 | Linux 32-bit x86 | cross-built |
| linux-arm | Linux ARM 32-bit | cross-built |
| linux-riscv64 | Linux RISC-V 64 | cross-built |
| linux-loong64 | Linux LoongArch 64 | cross-built |
| linux-ppc64le | Linux POWER little-endian | cross-built |
| linux-s390x | Linux IBM Z | cross-built |
| linux-mips64le | Linux MIPS 64 little-endian | go-toolchain-listed |
| android-arm64 | Android ARM64 | cross-built |
| android-arm | Android ARM 32-bit | requires-android-ndk |
| android-amd64 | Android x86-64 | requires-android-ndk |
| android-386 | Android x86 | requires-android-ndk |
| windows-amd64 | Windows x86-64 | cross-built |
| windows-arm64 | Windows ARM64 | cross-built |
| windows-386 | Windows x86 | go-toolchain-listed |
| windows-arm | Windows ARM 32-bit | go-toolchain-listed |
| darwin-amd64 | macOS Intel | cross-built |
| darwin-arm64 | macOS Apple Silicon | cross-built |
| freebsd-amd64 | FreeBSD x86-64 | cross-built |
| freebsd-arm64 | FreeBSD ARM64 | go-toolchain-listed |
| openbsd-amd64 | OpenBSD x86-64 | go-toolchain-listed |
| openbsd-arm64 | OpenBSD ARM64 | go-toolchain-listed |
| netbsd-amd64 | NetBSD x86-64 | go-toolchain-listed |
| netbsd-arm64 | NetBSD ARM64 | go-toolchain-listed |
| wasip1-wasm | WASI WebAssembly | cross-built |
| js-wasm | JavaScript WebAssembly | cross-built |
| portable-ir | IR portabel | portable |

Alias kompatibilitas **linux-amd64** diarahkan ke **linux-x86_64**.

## 3. Android ARM64

Compiler bootstrap Android ARM64 dicatat di artefak sumber **dist/unicorn26-android-arm64**. Dokumen platform menyatakan binary ini perlu validasi langsung pada perangkat sebelum disebut tervalidasi secara umum.

Untuk Termux, periksa ABI perangkat dan versi binary:

~~~sh
uname -m
getprop ro.product.cpu.abi
./unicorn26 version
~~~

Cross-build Android tidak boleh disamakan dengan cross-build Linux ARM64. Android memakai target/linker Android dan batasan ABI tersendiri.

## 4. Perbedaan host runtime dan executable program

Jika compiler bootstrap berjalan di Android ARM64, hal itu hanya memastikan host compiler/VM berjalan pada perangkat tersebut. Program **.un** yang dibangun menjadi **.uobj** tetap membutuhkan VM yang sesuai.

Demikian pula, compiler untuk Linux x86-64 tidak otomatis membuat semua program menjadi executable ELF native. Backend native ELF tahap awal hanya mendukung subset cetak literal.

## 5. Batas dukungan

Dokumen platform sumber tidak menyatakan dukungan penuh untuk:

- bare-metal microcontroller tanpa OS/runtime Go;
- firmware UEFI/BIOS, kernel mandiri, bootloader, atau hypervisor;
- backend native umum PE/COFF, Mach-O, dan Android PIE;
- GPU, kamera, sensor, modem, atau driver perangkat secara otomatis;
- iOS sebagai aplikasi distribusi App Store.

Akses perangkat keras memerlukan backend OS, API, driver, dan validasi target yang sesuai.

## 6. IR portabel

IR dapat dibawa ke target lain hanya jika:

1. VM target tersedia;
2. fitur runtime yang dipakai telah tersedia;
3. pustaka dan ABI host sesuai;
4. operasi berkas, jaringan, dan sistem operasi tersedia pada target.

IR portabel tidak membuat API OS-spesifik menjadi lintas platform secara otomatis.

## 7. Cross-build contoh

Linux ARM64:

~~~sh
GOOS=linux GOARCH=arm64 CGO_ENABLED=0 \
  go build -trimpath -o dist/unicorn26-linux-arm64 ./cmd/unicorn26
~~~

Windows x86-64:

~~~sh
GOOS=windows GOARCH=amd64 CGO_ENABLED=0 \
  go build -trimpath -o dist/unicorn26-windows-amd64.exe ./cmd/unicorn26
~~~

Untuk Android, gunakan konfigurasi NDK/linker Android yang sesuai. Jangan menukar target Linux dengan Android.
