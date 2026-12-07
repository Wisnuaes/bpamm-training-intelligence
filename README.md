# BPAMM Training Intelligence Dashboard

Platform analitik kinerja pelatihan, agenda kegiatan, dan pemantauan sebaran kompetensi aparatur secara geografis di seluruh Indonesia untuk **Balai Pelatihan Aparatur Metrologi dan Mutu (BPAMM) — Kementerian Perdagangan RI**.

> **DEMO DATA — NOT OFFICIAL BPAMM STATISTICS**  
> Seluruh data pelatihan, jumlah kehadiran, instansi, dan identitas peserta dalam mode bawaan merupakan data demonstrasi/simulasi untuk keperluan pengembangan dan pengujian antarmuka, bukan statistik resmi BPAMM.

---

## 1. Fitur Utama

1. **Overview Eksekutif & Peta Hero (`Overview`)**
   - Peta interaktif Indonesia tampil paling atas sebagai fokus utama bersama panel **Peringkat & Wawasan Wilayah**.
   - 6 kartu KPI utama: Total Program Pelatihan, Total Pelaksanaan (Kehadiran), Total Peserta Unik, Provinsi Terjangkau, Kabupaten/Kota Terjangkau, dan Persentase Realisasi Target.
   - Analisis cakupan geografis per 6 zona kepulauan Indonesia, tren bulanan/tahunan, distribusi kompetensi, **Linimasa Agenda**, dan arsip program terbaru.

2. **Peta Interaktif Indonesia (`IndonesiaChoroplethMap`)**
   - Menggunakan batas wilayah resmi **34 provinsi Indonesia** (`public/data/indonesia-provinces.geojson`, sumber BAKOSURTANAL 1:250.000 & Dukcapil).
   - Pewarnaan *choropleth* biru bertingkat untuk 5 metrik (*Peserta Unik*, *Total Pelaksanaan*, *Jumlah Program Diikuti*, *Cakupan Kab/Kota (%)*, *Tingkat Kelulusan (%)*), *hover tooltip*, kontrol zoom/reset, legenda dinamis, dan *drill-down* **Indonesia → Provinsi → Kabupaten/Kota**.

3. **Realisasi Pelatihan, Sebaran Peserta & Analisis Wilayah**
   - Filter multi-dimensi (Tahun, Bulan, Kategori Kompetensi, Jenis Pelatihan, Metode, Wilayah, Status, Fokus Program).
   - Identifikasi provinsi & kabupaten/kota belum terjangkau, matriks 34 provinsi × 5 bidang kompetensi, dan rekomendasi intervensi berbasis data.

4. **Agenda & Kalender Kegiatan 2026–2032 (`Agenda`)**
   - Daftar agenda dengan pencarian, filter status (`Berlangsung`, `Mendatang`, `Selesai`), tambah/hapus kegiatan, serta kalender **2026–2032** lengkap dengan **Tanggal Merah / Hari Libur Nasional Indonesia** (2026–2027 sesuai SKB 3 Menteri; 2028–2032 menggunakan hari libur tetap & proyeksi kalender hisab/astronomis).

5. **Pusat Pengelolaan Data Admin (`Kelola CSV`) & Keamanan PIN/Login**
   - Impor 1 file CSV atau *copy-paste* langsung dari Excel/Google Sheets (mendukung `,`, `;`, dan Tab `\t`) dengan pencocokan otomatis nama provinsi Indonesia (contoh: `Jawa Barat`, `Jabar`, `DIY`, `Sumut`).
   - Input cepat sebaran peserta per provinsi langsung via form admin dan penyimpanan lokal otomatis (`localStorage`).
   - Dilindungi **PIN Unik 6 Digit** dan **Login Email & Password** (SHA-256 + random salt via Web Crypto API) untuk mencegah perubahan data oleh pengunjung tidak berwenang. *(Catatan: penguncian sisi klien ditujukan untuk proteksi antarmuka browser; implementasi produksi multi-pengguna wajib dipasangkan dengan autentikasi backend API/SSO.)*

6. **Mode Gelap / Mode Terang & Mode TV**
   - Sakelar tema **Mode Terang** dan **Mode Gelap** (*Command Hub* modern) serta **Mode TV** layar penuh lengkap dengan indikator `LIVE` dan jam WIB *real-time*.

7. **Laporan & Ekspor**
   - Ekspor CSV (UTF-8 BOM untuk Excel), JSON snapshot, dan laporan eksekutif siap cetak/PDF.

---

## 2. Instalasi & Menjalankan Secara Lokal

Prasyarat: **Node.js 20+ (atau LTS)** dan **npm**.

```bash
# 1. Masuk ke direktori proyek
cd bpamm-training-intelligence

# 2. Pasang dependensi
npm install

# 3. Jalankan server pengembangan (development)
npm run dev

# 4. Typecheck & build produksi
npm run build

# 5. Pratinjau hasil build produksi
npm run preview
```

---

## 3. Catatan Keterbatasan

1. **Batas Wilayah Kabupaten/Kota:** Poligon GeoJSON resmi tersedia untuk 34 provinsi; tingkat Kabupaten/Kota ditampilkan melalui tabel peringkat terstruktur berkode resmi tanpa memfabrikasi poligon batas Kabupaten/Kota.
2. **Data Demonstrasi:** Data bawaan bersifat simulasi dan dapat diganti melalui fitur **Kelola CSV** atau adapter sumber data di `src/services/dataSource.ts`.
3. **Autentikasi Sisi Klien:** PIN dan akun admin di `src/services/adminAuth.ts` di-hash secara lokal dengan SHA-256 (tanpa kredensial hardcoded). Untuk keamanan tingkat produksi, hubungkan ke backend server/SSO.
