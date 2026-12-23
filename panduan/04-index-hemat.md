# Panduan Index Hemat

Index hemat berarti memberi tahu mesin pencari tentang halaman baru atau berubah penting secara efisien, tanpa mengirim ulang seluruh situs berulang kali dan tanpa mengklaim hasil yang belum terbukti.

## 1. Bedakan terkirim dan terindeks

Ini perbedaan terpenting dalam panduan ini.

- **Terkirim:** permintaan pengiriman diterima layanan. Contohnya sitemap terkirim, IndexNow merespons berhasil, atau permintaan index manual diterima alat pemilik situs.
- **Terindeks:** halaman benar-benar masuk indeks mesin pencari dan berpeluang muncul di hasil pencarian.

Pengiriman berhasil tidak menjamin halaman diindeks. Mesin pencari tetap menilai kualitas, keunikan, dan kelayakan halaman.

Kalimat laporan yang benar:

```text
URL terkirim melalui IndexNow pada 2026-01-10. Status terindeks belum terbukti.
```

Kalimat yang salah:

```text
URL sudah terindeks karena IndexNow berhasil.
```

## 2. Syarat halaman layak diindeks

Sebelum meminta index, pastikan halaman:

- dapat diakses publik dan mengembalikan status berhasil;
- tidak tertutup `noindex`;
- tidak diblokir robots.txt;
- canonical mengarah ke dirinya sendiri atau URL utama yang benar;
- isinya orisinal dan cukup mendalam;
- ditautkan dari halaman lain di blog;
- tercantum dalam sitemap;
- bukan duplikat halaman lain.

Mengirim halaman yang belum layak hanya membuang kuota dan perhatian mesin pencari.

## 3. Sitemap sebagai jalur utama

- Sitemap berisi URL yang layak diindeks saja.
- Perbarui sitemap otomatis saat artikel diterbitkan atau diubah penting.
- Kirim sitemap satu kali ke alat pemilik situs, lalu biarkan mesin pencari membacanya berkala.
- Periksa laporan sitemap: URL terkirim, URL terbaca, dan URL yang benar-benar terindeks adalah tiga angka berbeda.
- Jika alat melaporkan sitemap tidak dapat diambil padahal file dapat dibuka publik, catat apa adanya, periksa format dan akses file, dan jangan mengirim ulang membabi buta setiap hari.

## 4. IndexNow untuk halaman prioritas

IndexNow adalah cara memberi tahu beberapa mesin pencari bahwa URL baru atau berubah. Gunakan untuk:

- artikel baru yang penting;
- halaman yang diperbarui secara berarti;
- halaman yang dihapus agar mesin pencari segera tahu.

Aturan hemat:

- kirim satu URL per artikel baru, bukan seluruh arsip;
- jangan mengirim URL yang sama berulang kali dalam waktu singkat tanpa perubahan;
- catat tanggal, URL, dan respons layanan;
- respons berhasil berarti terkirim, bukan terindeks.

## 5. Permintaan index manual

Alat pemilik situs biasanya membatasi permintaan index manual per hari. Pakai kuota itu untuk halaman terpenting saja, misalnya halaman pilar baru atau artikel yang diperbarui besar-besaran. Artikel rutin cukup mengandalkan sitemap, internal link, dan IndexNow bila tersedia.

## 6. Internal link membantu penemuan

Mesin pencari menemukan halaman baru lebih cepat bila halaman itu ditautkan dari halaman yang sudah terindeks dan sering dikunjungi. Artikel baru yang menjadi halaman yatim lebih lambat ditemukan. Lihat `panduan/03-internal-link.md`.

## 7. Catatan status index

Simpan catatan per URL:

| URL | Tanggal tayang | Metode kirim | Tanggal kirim | Respons | Bukti terindeks | Tanggal bukti |
|---|---|---|---|---|---|---|
| /artikel-baru/ | 2026-01-10 | IndexNow | 2026-01-10 | Terkirim | Belum ada | - |

Kolom bukti terindeks hanya diisi dari alat pemilik situs atau pemeriksaan hasil pencarian yang dapat ditunjukkan. Jangan mengisi dari dugaan.

## 8. Jika halaman belum terindeks

Periksa berurutan sebelum mengirim ulang:

1. Apakah halaman dapat diakses tanpa login?
2. Apakah ada `noindex` atau blokir robots?
3. Apakah canonical menunjuk halaman lain?
4. Apakah isi terlalu tipis atau mirip halaman lain?
5. Apakah halaman ditautkan dari artikel terkait?
6. Apakah halaman ada di sitemap?
7. Apakah topiknya memang dicari dan layak peringkat?

Perbaiki penyebabnya, perbarui isi secara berarti, lalu kirim satu kali lagi. Mengirim ulang halaman yang sama tanpa perbaikan jarang mengubah hasil.

## 9. Halaman yang sengaja tidak diindeks

Tidak semua halaman harus terindeks. Halaman pencarian internal, halaman terima kasih, halaman duplikat parameter, dan halaman admin sebaiknya tidak diindeks. Menghemat index juga berarti tidak memaksa halaman tak layak masuk indeks.

## 10. Laporan index yang jujur

Laporan berkala memuat:

- jumlah URL terkirim pada periode ini;
- jumlah URL dengan bukti terindeks;
- jumlah URL terkirim tetapi belum terbukti terindeks;
- URL bermasalah dan penyebab yang diketahui;
- tindakan berikutnya.

Jangan menggabungkan angka terkirim dan terindeks menjadi satu klaim keberhasilan.
