# Dasbor SUMP Kota Balikpapan

Dasbor statis (HTML/CSS/JS murni, tanpa build) untuk Sustainable Urban Mobility Plan Kota Balikpapan:
visi dan lima misi SUMP, delapan lapis peta berkoordinat (aksesibilitas, lalu lintas & load factor, emisi & paparan, kebisingan, lingkungan, tata ruang, logistik, GEDSI),
bagian 16 KPI terintegrasi (baseline, target 2028/2030/2045, capaian per skenario, dan matriks keterkaitan setiap analisis dengan KPI),
bagian model transportasi, rujukan KPI pembangunan kota,
pilihan skenario SK-0/SK-1/SK-2, penggeser tahun 2026–2045, mode banding, unduhan data terbuka (CSV/GeoJSON),
dan kanal komentar per peta.

## Isi paket
| File | Fungsi |
|---|---|
| `index.html` | Seluruh dasbor dalam satu file: logika, tabel angka, geometri peta, jaringan jalan, dan logo (tertanam) |
| `.nojekyll` | Agar GitHub Pages menyajikan file apa adanya |

## Pasang di GitHub Pages
1. Buat repositori baru di GitHub (misalnya `dasbor-sump-balikpapan`).
2. Unggah semua file dari paket ini ke akar repositori (tombol **Add file → Upload files**), lalu **Commit**.
3. Buka **Settings → Pages**. Pada **Build and deployment**, pilih **Source: Deploy from a branch**, branch `main`, folder `/ (root)`, lalu **Save**.
4. Setelah 1–2 menit, dasbor tersedia di `https://<nama-akun>.github.io/<nama-repo>/`.

> `index.html` berdiri sendiri: bisa dibuka dengan klik ganda (tanpa internet) maupun lewat GitHub Pages.

## Koordinat dan peta dasar
Semua lapis peta tersimpan dalam koordinat geografis WGS84 (lintang–bujur). Peta menampilkan grid lintang–bujur,
pembacaan koordinat kursor (derajat-menit-detik dan desimal), skala batang, dan arah utara.
Tombol **OSM** menyalakan/mematikan peta dasar OpenStreetMap (perlu internet); tanpa internet lapis vektor tetap tampil.

## Kanal komentar
Bawaan: komentar disimpan di peramban pengunjung (localStorage). Agar komentar warga terkumpul di satu tempat,
aktifkan pengiriman sebagai **GitHub Issue**:

1. Buka `index.html`, cari baris `const GITHUB_REPO='';`
2. Isi dengan `akun/nama-repo`, misalnya `const GITHUB_REPO='bappeda-bpn/dasbor-sump-balikpapan';`
3. (Opsional) buat label `masukan-warga`, `aksesibilitas`, `lalu-lintas`, `emisi`, `lingkungan` di repositori.

Daftar tombol "Komentari peta …" ada di bagian Data terbuka. Tombol **Kirim sebagai GitHub Issue** lalu membuka formulir issue yang sudah terisi peta, skenario, tahun, dan zona.
Pengirim perlu akun GitHub. Untuk warga tanpa akun GitHub, ganti fungsi kirim dengan layanan formulir
(Google Form, Formspree) atau API milik Diskominfo.

## Catatan data
Semua angka berasal dari dokumen SUMP Kota Balikpapan (revisi 8 Desember 2026); nomor tabel disebut di setiap panel.
Angka per zona pada tahun proyeksi adalah proksi dasbor dan akan diganti keluaran model VISUM setelah kalibrasi.
Lihat bagian "Sumber dan catatan metode" di dasbor. Data agregat zona: CC BY 4.0.

## Analisis spasial
Menu "◆ Analisis spasial" memiliki mode Analisis tematik (9 tema: aksesibilitas/TOD, kemacetan, emisi, kebisingan, banjir, NKT, pola dan struktur ruang, logistik, GEDSI) yang menjalankan analisis bawaan beserta interpretasinya, serta menjalankan overlay (intersect, union, difference, clip, buffer, spatial join, dissolve, select by location) dan statistik spasial (regresi OLS + peta residual, Moran's I/LISA, Getis-Ord Gi*, kernel density, korelasi) langsung di peramban memakai Turf.js yang tertanam. Hasil dapat diunduh sebagai shapefile (zip, WGS84) atau GeoJSON. Data pengguna dapat diunggah dalam format GeoJSON atau shapefile zip.

## Kebisingan
Baseline kebisingan lalu lintas belum terukur. Lapis "Kebisingan" memperkirakan tingkat bising indikatif per ruas (Lsm, Leq puncak, LS siang, LM malam)
dengan pendekatan CoRTN dari LHR 2026 dan porsi kendaraan berat, dibandingkan dengan baku Kepmen LH 48/1996 (55/65/70 dB(A)).
Angka ini proksi untuk menentukan lokasi pengukuran, bukan pengganti pengukuran. Unduhan CSV tersedia di panel analisis.

## Keterkaitan dengan 16 KPI
Setiap panel analisis, tema analisis spasial, model, dan perbandingan skenario menampilkan baris "KPI terkait" yang menautkan ke tabel 16 KPI.
