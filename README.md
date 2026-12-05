# Dashboard Konten Sosial Media

Alat kerja sederhana untuk Social Media Specialist: merencanakan konten, mencatat hasilnya, lalu mengevaluasi performa, semua dalam satu halaman web.

**Demo:** (isi dengan link Vercel setelah dideploy)

## Fitur
- **Ringkasan:** KPI 30 hari terakhir dibanding 30 hari sebelumnya (jumlah konten, total reach, rata-rata engagement rate), engagement rate per platform dan per pilar konten, reach mingguan, dan konten terbaik.
- **Kalender:** jadwal konten per bulan beserta agenda.
- **Tracker & evaluasi:** catat hasil tiap konten (reach, suka, komentar, share, simpan, follower baru), beri evaluasi (Berhasil / Biasa / Perlu perbaikan), dan tulis pelajaran untuk konten berikutnya.
- **Bank ide:** simpan ide dan hook dengan prioritas, pilar, platform, dan format.

Engagement rate dihitung dari reach: (suka + komentar + share + simpan) / reach x 100.

## Cara memakai
1. Buka halamannya. Klik **Muat data contoh** untuk melihat tampilan dengan data fiktif, atau langsung klik **+ Konten baru** untuk mengisi data sendiri.
2. Isi konten yang sudah diposting beserta hasilnya, lalu lihat tab Ringkasan.

## Penyimpanan data
Data disimpan di **browser** yang kamu pakai (`localStorage`). Artinya:
- data tidak dikirim ke server mana pun,
- data tidak sinkron antar perangkat atau browser,
- menghapus data browser akan menghapus datanya.

## Teknologi
HTML, CSS, dan JavaScript dalam satu file, tanpa library tambahan. Font dari Google Fonts.

## Menjalankan atau men-deploy
Buka `index.html` langsung di browser, atau deploy repo ini ke Vercel atau GitHub Pages (tidak perlu pengaturan khusus).

## Pengembangan berikutnya
- Ekspor dan impor data (CSV atau JSON)
- Sinkronisasi antar perangkat
- Grafik tren engagement per bulan

## Catatan
Dibuat dengan bantuan Claude (AI) dan saya sesuaikan dengan kebutuhan kerja saya. Semua data di mode contoh adalah fiktif.

---
Dibuat oleh **Kharisma Hasna Bilqisyah** | [LinkedIn](https://linkedin.com/in/kharisma-hasna)
