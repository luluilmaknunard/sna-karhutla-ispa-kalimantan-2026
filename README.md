
# Analisis Jejaring Sosial Karhutla dan ISPA di Kalimantan (2026)

**Social Network Analysis of Government Actors, Volunteers, and Karhutla & ISPA Issues in Online News Coverage Across Kalimantan**

## Deskripsi Proyek

Repository ini merupakan dokumentasi kode, dataset, dan hasil analisis dari proyek Tugas Besar Mata Kuliah Analisis Sosial Media.

Penelitian ini menerapkan pendekatan *Social Network Analysis* (SNA) untuk menganalisis jaringan ko-kemunculan (*co-occurrence*) aktor, lembaga, dan isu terkait Kebakaran Hutan dan Lahan (Karhutla) serta Infeksi Saluran Pernapasan Akut (ISPA) dalam pemberitaan media daring di Kalimantan.

Analisis dilakukan terhadap pemberitaan selama periode **1 Agustus – 31 Oktober 2026**, dengan cakupan lima provinsi di Kalimantan.

## Latar Belakang

Kebakaran hutan dan lahan merupakan permasalahan lingkungan yang berdampak pada ekosistem, kesehatan, dan aktivitas masyarakat. Penanganan karhutla melibatkan berbagai pihak, termasuk pemerintah, lembaga penanggulangan bencana, aparat, serta kelompok relawan.

Pemberitaan media daring menjadi salah satu sumber informasi untuk memahami keterkaitan aktor, lembaga, dan isu yang muncul dalam diskusi publik mengenai karhutla dan dampak kesehatannya, termasuk ISPA.

Penelitian ini menggunakan konstruksi jaringan berbasis *co-occurrence* atau kemunculan bersama entitas dalam artikel berita. Melalui pendekatan tersebut, hubungan antaraktor dan isu dapat dipetakan berdasarkan kemunculannya dalam dokumen pemberitaan.

## Tujuan Penelitian

Penelitian ini bertujuan untuk:

1. Menganalisis karakteristik struktur jaringan ko-kemunculan aktor dan isu karhutla serta ISPA berdasarkan statistik dasar jaringan dan distribusi derajat.
2. Mengidentifikasi aktor dan topik yang memiliki posisi sentral serta klaster isu yang terbentuk berdasarkan analisis sentralitas dan deteksi komunitas.
3. Menganalisis pergeseran agenda pemberitaan karhutla dan ISPA selama Agustus–Oktober 2026 berdasarkan perubahan proporsi topik, sentralitas aktor, dan struktur komunitas bulanan.

## Rumusan Masalah

1. Bagaimana karakteristik struktur jaringan ko-kemunculan aktor dan isu karhutla serta ISPA dalam pemberitaan media daring di Kalimantan berdasarkan statistik dasar jaringan dan distribusi derajat?
2. Bagaimana posisi sentral aktor dan topik serta klaster isu yang terbentuk dalam jaringan pemberitaan berdasarkan analisis sentralitas dan deteksi komunitas?
3. Bagaimana pergeseran agenda pemberitaan karhutla dan ISPA di Kalimantan selama Agustus–Oktober 2026 berdasarkan perubahan proporsi topik, sentralitas aktor, dan struktur komunitas bulanan?

## Metodologi

Penelitian ini menggunakan pendekatan Social Network Analysis (SNA) dengan jaringan yang dikonstruksi berdasarkan kemunculan bersama aktor, lembaga, dan isu dalam artikel berita.

### 1. Data Collection & Preprocessing

- Pengumpulan artikel berita daring terkait karhutla dan ISPA.
- Scraping data pemberitaan dari sumber yang ditentukan.
- Identifikasi dan ekstraksi entitas aktor, lembaga, serta topik.
- Penyusunan kamus alias dan penyamaan entitas.
- Anonimisasi dan validasi hasil ekstraksi entitas.
- Penyusunan dataset terstruktur untuk konstruksi jaringan.

### 2. Network Structure Analysis

- Konstruksi jaringan ko-kemunculan aktor dan isu.
- Analisis statistik dasar jaringan.
- Analisis distribusi derajat simpul.
- Identifikasi karakteristik struktur jaringan.

### 3. Centrality & Community Detection

- Analisis ukuran sentralitas untuk mengidentifikasi posisi aktor dan topik dalam jaringan.
- Deteksi komunitas menggunakan algoritma Louvain.
- Identifikasi klaster isu dan entitas yang terlibat.
- Visualisasi jaringan dan interpretasi hasil analisis.

### 4. Temporal Analysis

- Analisis perubahan proporsi topik pemberitaan secara bulanan.
- Analisis perubahan sentralitas aktor antarperiode.
- Perbandingan struktur komunitas jaringan bulanan.
- Identifikasi pergeseran agenda pemberitaan selama periode penelitian.

## Struktur Repository

```text
sna-karhutla-ispa-kalimantan-2026/
│
├── 1_raw_dataset/
│   └── article_urls.csv
│
├── 2_processed_dataset/
│   ├── articles.csv
│   ├── nodes.csv
│   ├── edges.csv
│   └── mentions.csv
│
├── 3_notebooks/
│   ├── RM1_network_structure.ipynb
│   ├── RM2_centrality_community.ipynb
│   └── RM3_temporal_analysis.ipynb
│
├── 4_visualization/
│
├── 5_output/
│
├── README.md
└── requirements.txt
```

*Catatan: Struktur folder merupakan gambaran dokumentasi repository dan dapat disesuaikan dengan struktur file aktual.*

## Pembagian Tugas

| Anggota | Peran | Tanggung Jawab |
|---|---|---|
| Farand | Data Collection & Preprocessing | Pengumpulan data, scraping berita, preprocessing, penyusunan kamus alias, anonimisasi, penyamaan entitas, validasi NER, serta penyusunan dataset jaringan. |
| Annisa | Network Structure & Temporal Analysis | Analisis struktur jaringan, statistik dasar, distribusi derajat, analisis temporal, visualisasi tren, serta penyusunan datasheet. |
| Lu'luil | Centrality & Community Detection | Analisis sentralitas, deteksi komunitas menggunakan Louvain, visualisasi jaringan menggunakan Gephi/NetworkX, serta interpretasi hasil analisis. |

## Batasan Interpretasi

Jaringan dalam penelitian ini dibangun berdasarkan hubungan ko-kemunculan (*co-occurrence*) entitas dalam artikel berita.

Dengan demikian, keterhubungan antaraktor atau antara aktor dan isu menunjukkan kemunculan bersama dalam dokumen pemberitaan, bukan bukti interaksi, komunikasi, kolaborasi, maupun koordinasi langsung antaraktor.

Hasil analisis merepresentasikan pola keterkaitan dalam pemberitaan media daring pada periode penelitian dan tidak secara langsung menggambarkan keseluruhan kondisi atau hubungan nyata di lapangan.

## Periode Penelitian

**1 Agustus – 31 Oktober 2026**

Cakupan wilayah: Lima provinsi di Kalimantan, Indonesia.

## Mata Kuliah

Analisis Sosial Media

## Jenis Proyek

Tugas Besar Kelompok – Data Science
