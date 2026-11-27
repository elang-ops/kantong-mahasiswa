# Kantong Mahasiswa

Website pencatat keuangan mahasiswa: pemasukan, pengeluaran, anggaran bulanan, kategori, dan ekspor CSV.

## Fitur per versi

| Fitur | GitHub Pages / lokal | Claude (artifact) |
|---|---|---|
| Catat manual, anggaran, kategori, CSV | Ya | Ya |
| Scan screenshot bukti QRIS | Tidak | Ya |
| Penyimpanan | Browser (localStorage) | Database artifact per pengguna |

Scan otomatis memakai Claude yang hanya tersedia saat halaman dibuka sebagai artifact di claude.ai.

## Menjalankan

Buka `index.html` di browser. Tidak perlu instalasi.

## Terbitkan dengan GitHub Pages

1. Unggah `index.html` dan `README.md` ke repository.
2. Buka **Settings > Pages**.
3. Pilih **Deploy from a branch**, lalu branch `main` dan folder `/ (root)`.
4. Simpan dan tunggu alamat website muncul.

## Catatan

Data tidak tersinkron antar perangkat dan hilang jika data browser dihapus.
