# Kalkulator Gaji & Lembur

Website satu file (index.html) untuk mencatat lembur harian dan menghitung perkiraan gaji bersih per periode cutoff.

## Fitur
- Tab 1: input lembur per tanggal (pengali 1.5x / 2.0x / 3.0x / 4.0x, sesuai PP 35/2021) — tabel bisa diedit seperti Excel
- Tab 2: laporan gaji per periode cutoff — Gaji Pokok mengikuti UMR daerah (UMK Jawa Barat / UMP 38 provinsi, tahun 2026 & 2027) atau custom, tunjangan dan potongan bebas ditambah/diubah
- Rumus: upah per jam = (GP + tunjangan tetap) / 173; uang lembur = jam konversi x upah per jam
- Data tersimpan otomatis di browser (localStorage), tanpa server

## Cara pakai
Buka index.html di browser, atau akses versi online-nya. Semua data mulai dari kosong — isi lewat Tab 1 dan Tab 2.

Angka hasil perhitungan adalah perkiraan; angka final mengikuti slip gaji resmi perusahaan.
