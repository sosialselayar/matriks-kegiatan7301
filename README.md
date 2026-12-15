# Matriks Kegiatan Sosial: sambungan jadwal ke Dashboard dan Google Calendar

Berkas: `Code.gs` dan `index.html` (versi terbaru yang Anda unggah, plus perubahan di bawah).

## Yang berubah
- Jadwal pelaksanaan punya **Pelatihan** (selain Pemutakhiran dan Pendataan). Pelatihan ikut reminder dan tab Kalender.
- Baris baru **Dashboard** di kotak jadwal: dropdown **Tahun**, **Survei**, dan **Periode** untuk menghubungkan survei ini ke survei di Dashboard Statistik Sosial.
- Bila terhubung: jadwal diambil dari Dashboard saat halaman dimuat, dan perubahan dikirim ke Dashboard saat menyimpan. Dashboard meneruskannya ke Kalender Hub, yang mencatatnya ke Google Calendar (acara tidak ganda).
- Saat pertama kali dihubungkan: kalau jadwal di Dashboard masih kosong, isi Matriks dikirim ke Dashboard; kalau sudah terisi, isi Dashboard yang dipakai.
- Sheet `Meta` mendapat 3 kolom baru (`mulai_pl`, `selesai_pl`, `dsb`) otomatis saat menyimpan.

## Memasang
1. Di `Code.gs` baru, isi kembali dua ID di baris atas (`SRC_ID` dan `MATRIK_ID`) dengan nilai Anda yang sekarang. Di `index.html` baru, isi kembali `API_URL` bila versi GitHub dipakai.
2. **Project Settings → Script properties → Tambah**: `DSB_URL` = URL web app Dashboard (berakhiran `/exec`).
3. Deploy versi baru. Saat diminta, setujui izin "menghubungkan ke layanan eksternal" (UrlFetchApp).
4. Pastikan Dashboard sudah di-deploy dengan `Code.gs` dan `CalendarSync.gs` terbaru dan tahun yang dituju pernah dibuka di Dashboard (dropdown Tahun di Matriks hanya menampilkan tahun yang sudah tersimpan di Dashboard).

## Catatan
- Perubahan di Dashboard muncul di Matriks setelah halaman dimuat ulang.
- Jika dua orang mengedit jadwal yang sama, yang menyimpan terakhir yang berlaku.
- Jika Google Calendar gagal, jadwal tetap tersimpan dan muncul pesan alasannya.
