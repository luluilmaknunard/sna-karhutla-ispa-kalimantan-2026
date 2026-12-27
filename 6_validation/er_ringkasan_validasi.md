# Validasi penyamaan entitas (entity resolution)

PIC: Farand. Dikerjakan 20 Desember 2026 pada dataset v1 (snapshot 28 November 2026). Penilaian dilakukan manual dengan bantuan AI: setiap kasus dicek terhadap kalimat di artikel sumbernya.

## Cara kerja penyamaan entitas di pipeline

Penyamaan entitas ada di notebook 3_preprocessing_ner.ipynb, bagian 5 dan 7.2. Urutannya:

1. **Pembersihan per entitas (`bersihkan_entitas`):** entitas dibuang jika skornya di bawah 0,80, diawali huruf kecil, berupa nama media, kata umum, atau nama wilayah. Jabatan di depan nama lembaga dipotong ("Kepala BPBD Kalteng" menjadi "BPBD Kalteng"). Nama provinsi disingkat ("Kalimantan Tengah" menjadi "Kalteng").
2. **Kamus `ALIAS`:** 20 pasangan bentuk panjang atau variasi menuju label baku, misalnya "badan nasional penanggulangan bencana" menjadi BNPB dan "kemenkes" menjadi Kementerian Kesehatan. Kamus ini disusun manual dari kesalahan yang terlihat di pilot 80 artikel, lalu ditambah saat meninjau daftar lembaga.
3. **Pola pemerintah daerah (`POLA_PEMDA`):** "Pemerintah Provinsi Kalteng" dan "Pemprov Kalteng" disatukan menjadi Pemprov Kalteng, begitu juga Pemkab dan Pemkot.
4. **Lembaga induk (`INDUK`):** unit lembaga pusat digabung ke induknya, misalnya BMKG Stasiun Supadio menjadi BMKG dan Daops Manggala Agni menjadi Manggala Agni. Lembaga daerah tetap dipisah per wilayah.
5. **Penyatuan nama tokoh dalam satu artikel (`satukan_nama`):** nama pendek disatukan ke nama panjang di artikel yang sama, misalnya "Raja Juli" menjadi "Raja Juli Antoni", asalkan hanya ada satu nama panjang yang cocok.
6. **Anonimisasi (`jabatan_tokoh`):** nama tokoh diganti jabatan yang paling sering muncul di depannya di teks. Akibatnya, semua orang dengan label jabatan yang sama menjadi satu simpul.

## Hasil validasi

| Bagian yang dicek | Jumlah kasus | Hasil |
|---|---|---|
| A. Perubahan label akibat pembersihan pada sampel validasi NER (30 artikel) | 49 dari 167 entitas lolos | 43 benar, 3 benar tetapi formatnya membuat simpul ganda, 2 salah, 1 ragu. Presisi 46 dari 48 (95,8%) |
| B. Penggabungan tokoh lewat label jabatan yang sama | 170 nama pada 67 label | 113 varian nama orang yang sama, 8 orang berbeda dengan jabatan yang memang sama, 40 salah gabung, 9 ragu. Presisi 121 dari 161 (75,2%). Dihitung per artikel: 89,1% |
| C. Lembaga yang seharusnya satu tetapi masih terpisah | 113 kelompok, 259 simpul | 109 kelompok pasti sama (251 simpul), 4 ragu. Jika digabung, jumlah simpul berkurang 142 (6,7% dari 2.114) |

## Temuan utama

1. **Kata "Wakil" hilang dari label jabatan (22 dari 40 salah gabung).** Fungsi `jabatan_dari_teks` mengambil kata jabatan terakhir sebelum nama, sehingga "Wakil Gubernur Kalteng" terbaca "Gubernur Kalteng", dan "Wakil Menteri Kesehatan" terbaca "Menteri Kesehatan". Contoh: Wakil Gubernur Kalteng, Kalbar, Kalsel, dan Kaltim tergabung ke simpul gubernurnya, dan Wakil Presiden tergabung ke simpul Presiden.
2. **Potongan nama dan pangkat ikut menjadi tokoh.** Contoh: "Jenderal" tergabung ke Menteri Pertahanan, "Kumbang" (nama orangutan) tergabung ke Direktur Operasional YIARI, dan "Joko" (bagian nama embung) tergabung ke Presiden.
3. **Singkatan dalam kurung membuat lembaga ganda.** Contoh: BPBD Kaltim, Badan Penanggulangan Bencana Daerah (BPBD) Kaltim, dan Samarinda Badan Penanggulangan Bencana Daerah (BPBD) Kaltim tercatat sebagai tiga simpul. Bentuk ini paling banyak ditemukan pada BPBD, BKSDA, Dinas Kehutanan, Dinas Kesehatan, Polda, dan Pemprov.
4. **Jabatan masih lolos sebagai lembaga (25 label).** Contoh: "Pelaksana Tugas Kepala BPBD Kalbar" dan "Kasubsi PIDM Seksi Humas Polres Melawi".

## Dampak terhadap analisis

- Simpul gubernur, presiden, dan menteri yang menyerap wakilnya akan terlihat lebih sentral daripada seharusnya. Ini perlu disebut saat membahas peringkat sentralitas tokoh.
- Lembaga ganda membagi bobot satu lembaga ke beberapa simpul, sehingga sentralitas lembaga daerah seperti BPBD dan BKSDA cenderung lebih rendah dari seharusnya.
- Proporsi kesalahan yang terukur (presisi 75,2% untuk penggabungan tokoh dan 6,7% simpul lembaga yang masih ganda) tidak mengubah gambaran besar jaringan, tetapi membatasi tafsir peringkat di tingkat individu.

## Keputusan dan rekomendasi

- **Dataset final tetap v1.** Semua notebook RM1 sampai RM3 sudah memakai v1 (kode SHA-256 sama), dan perbaikan di atas akan mengubah semua angka 8 hari sebelum batas pengumpulan. Temuan ini dicatat sebagai keterbatasan di laporan.
- **Perbaikan untuk versi berikutnya:**
  - kenali "Wakil", "Wakapolda", "Wakapolres", dan "Wamen" sebagai bagian jabatan
  - buang isi dalam kurung sebelum mencocokkan label lembaga
  - buang awalan nama kota dan awalan jabatan di label lembaga
  - tambahkan daftar kata yang tidak boleh menjadi nama tokoh, seperti pangkat dan nama satwa

## File pendukung

- er_validasi_lembaga.csv: 113 kelompok lembaga ganda beserta penilaiannya (bagian C).
- er_validasi_sampel_pembersihan_PRIVAT.csv (bagian A) dan er_validasi_tokoh_PRIVAT.csv (bagian B): memuat nama asli, jadi hanya disimpan di folder privat processed milik Farand, tidak di Deliverables.
