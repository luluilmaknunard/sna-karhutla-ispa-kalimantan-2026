# Simpul di luar komponen terbesar dan artikel tanpa simpul topik (T-05)

PIC: Farand. Dikerjakan 20 Desember 2026 pada dataset v1.

## Lima simpul di luar komponen terbesar

Jaringan punya 5 komponen berukuran 2.109, 2, 1, 1, dan 1 simpul. Semua simpul di luar komponen terbesar berasal dari artikel yang hanya memuat 1 sampai 2 entitas dan tidak memuat kata dari kamus 14 topik. Karena simpul topik adalah penghubung utama antarartikel, artikel seperti ini tidak tersambung ke jaringan utama.

| Simpul | Jenis | Artikel | Relevan dengan karhutla | Saran |
|---|---|---|---|---|
| Kasubsi PIDM Seksi Humas Polres Melawi | Pasangan yang hanya saling terhubung | Detik, 22 Sep, lansia meninggal di lokasi karhutla Melawi | Ya | Label ini jabatan, seharusnya Polres Melawi |
| Satreskrim Polres Melawi | Pasangan yang hanya saling terhubung | Artikel yang sama | Ya | Pertahankan |
| BKOM (Balai Kesehatan Olahraga Masyarakat Kalsel) | Simpul terisolasi | ANTARA, 31 Agu, imbauan pakai masker | Ya | Pertahankan, kamus topik belum memuat kata masker |
| Dinas Kebudayaan Daerah Istimewa Yogyakarta | Simpul terisolasi | Detik, 13 Sep, artikel tentang tenggiling | Tidak, hanya disebut sebagai sumber tulisan | Buang pada versi berikutnya |
| Dinas Sosial (Dinsos) Kalsel | Simpul terisolasi | ANTARA, 26 Agu, dapur umum untuk satgas | Ya | Pertahankan, kamus topik belum memuat tema bantuan |

Kesimpulan: empat dari lima simpul relevan dengan karhutla. Mereka terpisah karena keterbatasan kamus topik, bukan karena tidak berkaitan. Ini alasan analisis tidak langsung memakai LCC: membuang komponen kecil sama dengan membuang aktor kesehatan, sosial, dan penegakan hukum yang memang diberitakan.

## 107 artikel tanpa simpul topik

107 dari 1.781 artikel relevan (6%) tidak punya simpul topik: Detik 58, ANTARA 39, CNN Indonesia 10. Panjangnya wajar (median 325 kata, artikel relevan lain median 368 kata).

Kata yang paling sering muncul di artikel tersebut tetapi tidak ada di kamus topik:

| Tema | Jumlah artikel |
|---|---|
| karhutla (dipakai untuk menyaring artikel, sengaja tidak dijadikan topik) | 102 |
| kebakaran hutan atau lahan | 94 |
| satwa (orangutan, tenggiling, bekantan) | 30 |
| bantuan atau dapur umum | 29 |
| kesehatan atau penyakit | 27 |
| asap tanpa kata "kabut asap" | 26 |
| rapat atau koordinasi | 22 |
| pencegahan atau sosialisasi | 22 |

Satu artikel (Detik, 21 Sep, tentang BBM subsidi di Kaltim) tidak memuat kata karhutla sama sekali dan kemungkinan salah lolos penyaringan.

Saran untuk versi berikutnya: tambahkan topik Satwa terdampak, Bantuan dan anggaran, serta perluas topik Kabut asap dengan kata "asap". Untuk dataset final v1, cukup dicatat sebagai keterbatasan.

File pendukung: t05_simpul_di_luar_lcc.csv dan t05_artikel_tanpa_topik.csv.
