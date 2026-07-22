# SIP-DADES — Proposal untuk Bakeuda Kabupaten Purbalingga

Halaman proposal ini adalah satu file statis (`index.html`) yang bisa langsung di-*host* sebagai **GitHub Pages** di repo [`asepsafrudin/SIP-DADES`](https://github.com/asepsafrudin/SIP-DADES) tanpa proses build.

Sudah terisi dengan data:
- **Pengaju:** Asep Safrudin — Freelance Fullstack Apps Developer (asepsafrudin@gmail.com · 0857-1722-3889)
- **Target:** Bakeuda Kabupaten Purbalingga, Provinsi Jawa Tengah

## Membersihkan repo lama, lalu mengganti dengan file ini

Karena repo `SIP-DADES` sudah terisi konten lain dan Anda ingin dikosongkan dulu:

```bash
# 1. Clone repo yang sudah ada
git clone https://github.com/asepsafrudin/SIP-DADES.git
cd SIP-DADES

# 2. Buat branch orphan (tanpa riwayat commit lama) agar benar-benar bersih
git checkout --orphan clean-main

# 3. Hapus semua file lama dari working directory
git rm -rf .

# 4. Salin 3 file proposal ini ke dalam folder repo
#    (index.html, LICENSE, README.md — dari folder unduhan Claude)
cp /path/ke/unduhan/index.html .
cp /path/ke/unduhan/LICENSE .
cp /path/ke/unduhan/README.md .

# 5. Commit dan timpa branch main
git add index.html LICENSE README.md
git commit -m "Reset repo — proposal SIP-DADES untuk Bakeuda Purbalingga"
git branch -D main
git branch -m main
git push -f origin main
```

> Perintah `push -f` menimpa riwayat lama di GitHub secara permanen — pastikan Anda memang tidak butuh riwayat commit sebelumnya.

## Aktifkan GitHub Pages

**Settings → Pages → Source: branch `main`, folder `/root`** — halaman akan tersedia di:

```
https://asepsafrudin.github.io/SIP-DADES/
```

Bagikan tautan tersebut langsung ke Bakeuda Purbalingga, atau lampirkan sebagai referensi digital pada surat pengantar fisik.

## Struktur file

```
.
├── index.html   # Halaman proposal (tidak butuh dependency build)
├── LICENSE      # Lisensi proprietary — melindungi hak cipta isi proposal
└── README.md    # Panduan ini
```

## Lisensi

Seluruh isi proposal ini bersifat **proprietary**, hak cipta Asep Safrudin — lihat berkas [`LICENSE`](./LICENSE). Tidak boleh disalin, didistribusikan, atau digunakan pihak ketiga tanpa izin tertulis.
