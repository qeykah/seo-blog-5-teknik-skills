# Skills SEO Blog 5 Teknik

Kumpulan skill, panduan, template, contoh, prompt, dan checklist QC untuk mengelola blog dengan lima teknik SEO secara bersamaan:

1. **On-Page SEO**
2. **Off-Page SEO**
3. **Technical SEO**
4. **Local SEO**
5. **Content SEO**

Repo ini dibuat agar manusia dan agent AI dapat meriset kata kunci, menulis artikel orisinal, membangun internal link, menghemat kuota index, dan mengaudit blog dengan cara yang jujur, terukur, dan aman.

## Prinsip utama

- Lima teknik SEO selalu dicek bersama, bukan dipilih salah satu.
- Status tiap teknik dilaporkan apa adanya, termasuk bagian yang belum dikerjakan atau membutuhkan akses pemilik situs.
- Artikel harus orisinal. Menyalin, memparafrase tipis, atau mengganti kata dari sumber lain bukan anti-plagiat.
- Off-Page hanya jalur sah. Dilarang spam komentar, membeli tautan, membuat jaringan situs palsu, atau memposting atas nama orang lain tanpa izin.
- Local SEO tidak boleh mengarang alamat, nomor telepon, jam buka, ulasan, atau lokasi usaha.
- Terkirim ke mesin pencari tidak sama dengan terindeks. IndexNow terkirim, sitemap terkirim, dan permintaan index terkirim hanya berarti pengiriman berhasil, bukan bukti halaman sudah terindeks.
- Biaya, publikasi, deploy, pembuatan akun, perubahan DNS, dan perubahan produksi membutuhkan persetujuan pemilik terlebih dahulu.
- Jangan menyimpan kata sandi, token, kunci API, email pribadi, atau rahasia lain di repo ini.

## Struktur repo

```text
.
├── README.md
├── SKILL.md
├── .gitignore
├── panduan/
│   ├── 01-riset-kata-kunci.md
│   ├── 02-menulis-artikel.md
│   ├── 03-internal-link.md
│   ├── 04-index-hemat.md
│   └── 05-audit-seo-blog.md
├── seo/
│   └── lima-teknik-seo.md
├── template/
│   ├── brief-artikel.md
│   ├── template-artikel.md
│   └── kalender-konten.md
├── contoh/
│   ├── contoh-artikel.md
│   └── contoh-kalender-konten.md
├── prompt/
│   └── prompt-agent-seo-blog.md
└── qc/
    ├── checklist-qc-pra-publikasi.md
    ├── cek-anti-plagiat.md
    └── laporan-audit.md
```

## Cara memakai

### Untuk manusia

1. Baca `seo/lima-teknik-seo.md` untuk memahami lima teknik dan statusnya.
2. Ikuti `panduan/01-riset-kata-kunci.md` sebelum menentukan topik.
3. Isi `template/brief-artikel.md` untuk setiap artikel.
4. Tulis artikel memakai `template/template-artikel.md`.
5. Susun jadwal memakai `template/kalender-konten.md`.
6. Sebelum publikasi, jalankan `qc/checklist-qc-pra-publikasi.md` dan `qc/cek-anti-plagiat.md`.
7. Setelah publikasi, ikuti `panduan/04-index-hemat.md` dan catat status index secara jujur.
8. Audit berkala memakai `panduan/05-audit-seo-blog.md` dan `qc/laporan-audit.md`.

### Untuk agent AI

Salin isi `SKILL.md` ke instruksi agent, atau salin `prompt/prompt-agent-seo-blog.md` sebagai prompt awal. Agent wajib berhenti dan meminta persetujuan sebelum tindakan berbiaya, publikasi, deploy, pembuatan akun, perubahan DNS, atau perubahan produksi.

## Alur kerja ringkas

```text
Riset kata kunci
  -> brief artikel
  -> penulisan orisinal
  -> internal link
  -> QC anti-plagiat dan pra-publikasi
  -> persetujuan publikasi
  -> publikasi
  -> pengiriman index hemat
  -> pencatatan status terkirim versus terindeks
  -> audit lima teknik
  -> perbaikan berikutnya
```

## Status yang harus dibedakan

Gunakan label status berikut secara konsisten:

- `SUDAH DILAKUKAN` — pekerjaan selesai dilakukan.
- `SUDAH DIUJI` — hasil sudah dibuktikan dengan pengujian nyata.
- `BELUM DIUJI` — pekerjaan selesai tetapi belum dibuktikan.
- `SEDANG DIKERJAKAN` — proses masih berjalan.
- `RENCANA` — belum dikerjakan.
- `MEMERLUKAN AKSES` — membutuhkan akun atau akses pemilik.
- `MEMERLUKAN PERSETUJUAN` — membutuhkan keputusan pemilik sebelum lanjut.

Jangan menulis "sudah terindeks" hanya karena sitemap atau IndexNow berhasil dikirim. Tulis "terkirim, belum terbukti terindeks" sampai ada bukti dari alat pemilik situs atau hasil pencarian yang dapat diverifikasi.

## Batasan

Repo ini adalah panduan kerja, bukan jaminan peringkat. Hasil SEO bergantung pada kualitas konten, persaingan topik, kondisi teknis situs, reputasi domain, dan perubahan algoritma mesin pencari. Tidak ada teknik sah yang dapat menjamin posisi pertama.

## Lisensi penggunaan

Gunakan, salin, dan sesuaikan isi repo ini untuk kebutuhan blog Anda. Pertahankan prinsip kejujuran status, anti-plagiat, dan jalur Off-Page yang sah saat membagikannya kembali.

## Pendukung animasi visual dan produksi video 3D

Repo ini sekarang punya `panduan/pendukung-animasi-visual-3d.md`.
Panduan itu adaptasi metode anime.js dan react-spring dan PixiJS dan p5.js dan D3 untuk visual pendukung artikel yang ringan dan tidak merusak kecepatan halaman.
Panduan membantu agent memilih library untuk gerakan halus dan partikel dan simulasi dan visual data dan lapisan kedalaman pseudo 3D.
Kode repo asing tidak dijalankan dan tidak disalin.
Lisensi tiap library wajib dicek ulang sebelum dipakai.
