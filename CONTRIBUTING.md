# Panduan Kontribusi

Terima kasih sudah berkontribusi. Panduan ini berlaku untuk semua repositori
PT Nanu Tech Solution yang menerima kontribusi eksternal.

## Alur Kerja

1. Fork repositori, buat branch dari branch utama: `fitur/<nama-singkat>` atau `perbaikan/<nama-singkat>`.
2. Buat perubahan sekecil mungkin dan fokus pada satu tujuan.
3. Jalankan test suite proyek (`php artisan test` untuk Laravel, atau smoke test pada README repo).
4. Buka Pull Request dengan template yang tersedia; jelaskan masalah, solusi, dan cara pengujian.

## Konvensi Commit

Gunakan pesan commit yang jelas, diawali kata kerja, contoh:

- `Tambah modul laporan keuangan`
- `Perbaiki perhitungan kembalian POS`
- `CI: perbarui workflow Dependabot`

## Standar Kode

- Ikuti gaya kode bawaan proyek (Laravel Pint untuk Laravel, PSR-12 untuk PHP native).
- Jangan meng-commit berkas `.env`, kunci rahasia, atau data produksi.
- Setiap fitur baru wajib disertai test atau langkah verifikasi manual yang terdokumentasi.

## Rilis

Rilis dibuat dari tag `vMAJOR.MINOR.PATCH` (mis. `v0.2.0`) dan workflow
`release.yml` akan membuat GitHub Release dengan catatan otomatis.
