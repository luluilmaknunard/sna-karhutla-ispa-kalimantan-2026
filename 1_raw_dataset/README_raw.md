# Raw dataset Kelompok 6

Hasil pengumpulan 27 November 2026 dan keluaran NER sebelum dibersihkan. Folder ini untuk penilaian dosen, bukan untuk dipublikasikan, karena memuat teks berita lengkap.

| File | Baris | Asal | Isi |
|---|---|---|---|
| gkg_urls.csv | 1.824 | GDELT GKG via BigQuery (query ada di collection_log.json) | URL ANTARA dan CNN Indonesia yang memuat kata kunci karhutla di alamatnya |
| detik_index.csv | 3.053 | Halaman indeks detikKalimantan per tanggal | Semua judul di indeks dan penanda judul yang cocok dengan kata kunci (1.125 cocok) |
| article_urls.csv | 2.949 | Gabungan dua sumber di atas setelah normalisasi dan hapus duplikat | URL kandidat beserta portal dan tanggal temu |
| articles_raw.csv | 2.949 | Requests dan Trafilatura | Teks, judul, tanggal terbit, dan status pengambilan setiap artikel kandidat |
| ner_raw.csv | semua entitas | cahya/NusaBert-ner-v1.3 | Entitas mentah per artikel: teks entitas, label model, skor, konteks, hasil pembersihan |
| collection_log.json | 1 | Notebook 2_data_collection | Waktu run, user agent, query BigQuery (3,3 GB diproses), jumlah per portal |
| MANIFEST_SHA256_raw.txt | 5 | | Kode SHA-256 file raw. ner_raw.csv dihitung terpisah di Colab karena ukurannya 14,1 MB |

Catatan:
- Tanggal terbit 48 artikel ANTARA kosong atau tidak wajar, sehingga diganti tanggal temu.
- Cek robots.txt di kode masih mengizinkan pengambilan jika terjadi error saat membaca robots.txt. Ini dicatat sebagai keterbatasan.
- Hak cipta teks berita tetap milik masing-masing portal.
