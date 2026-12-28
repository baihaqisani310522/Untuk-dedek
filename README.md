# Petualangan Ulang Tahun

Game pixel 2D untuk ucapan ulang tahun. Pemain mengendarai motor mengikuti pemandu ke lima tempat, menyusun puzzle foto, lalu meniup lilin dan membaca surat.

## Isi folder

| File | Fungsi |
| --- | --- |
| `index.html` | Seluruh game. Teks, nama tempat, dan surat ada di bagian `CONFIG` di dekat awal file. |
| `foto.jpg` | Foto untuk puzzle. Ganti dengan foto lain, tetap pakai nama `foto.jpg`. |

## Menerbitkan lewat GitHub Pages

1. Buka github.com, klik **New repository**. Beri nama, misalnya `ultah` (pakai nama yang sulit ditebak).
2. Di halaman repo, klik **uploading an existing file**, lalu seret `index.html`, `foto.jpg`, dan `README.md`. Klik **Commit changes**.
3. Buka **Settings → Pages**. Di bagian **Build and deployment**, pilih **Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Tunggu satu sampai dua menit. Alamatnya muncul di halaman yang sama: `https://NAMA-GITHUB-KAMU.github.io/NAMA-REPO/`.

## Mengubah isi

- Buka `index.html` di editor teks, cari `const CONFIG`.
- `nama` dan `pengirim`: panggilan dan nama pengirim.
- `tujuan`: nama tempat dan pesan di setiap tempat (`tempat`, `pandu`).
- `cintaPertama`: pesan sebelum dan sesudah puzzle.
- `surat`: surat sebelum kue. `suratAkhir`: pesan penutup.
- Setelah mengubah di GitHub, tunggu satu sampai dua menit lalu muat ulang halaman.

## Mencoba di komputer

Klik dua kali `index.html`. Foto dan game berjalan tanpa server. Font pixel butuh internet; tanpa internet, huruf memakai font bawaan.

## Privasi

- Repo GitHub Pages gratis harus publik, jadi siapa pun yang tahu alamat repo bisa melihat kode, pesan, dan foto.
- Halaman ini memakai `noindex` agar tidak muncul di mesin pencari, tapi itu bukan kunci. Bagikan alamatnya hanya ke orang yang dituju.
- Kalau ingin lebih tertutup, gunakan repo privat dengan paket GitHub berbayar, atau tempat hosting lain yang mendukung proteksi kata sandi.

## Kontrol

- Layar sentuh: tombol di layar. Keyboard: panah kiri/kanan atau A/D untuk gas dan rem, panah atas, W, atau Spasi untuk melompat, H untuk klakson.
