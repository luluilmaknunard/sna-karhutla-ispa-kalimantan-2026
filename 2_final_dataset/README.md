# **Dataset final: jaringan ko-kemunculan berita karhutla Kalimantan (Agustus sampai Oktober 2026\)**

Kelompok 6, Analisis Jejaring Sosial, S1 Sains Data Telkom University Anggota: Annisa Azzahra Rahmah, Lu'luil Maknun Ardiansyah, Farand Diy Dat Mahazalfaa Versi: v1, snapshot 28 November 2026\. Versi ini dipakai semua notebook RM1 sampai RM3 (kode SHA-256 sama, lihat MANIFEST\_SHA256.txt).

**Bahasa:** [Bahasa Indonesia](https://claude.ai/chat/497d3222-c6e6-456e-9a80-8efec61a6141#bahasa-indonesia) \| [English](https://claude.ai/chat/497d3222-c6e6-456e-9a80-8efec61a6141#english)

---

## **Bahasa Indonesia**

### **Ringkasan**

Jaringan ko-kemunculan tokoh, lembaga, dan topik dari 1.781 artikel berita daring (ANTARA, CNN Indonesia, Detik) tentang kebakaran hutan dan lahan di Kalimantan, 1 Agustus sampai 31 Oktober 2026\. Jaringan berisi 2.114 simpul dan 21.813 sisi tidak berarah dan berbobot.

### **Isi folder**

| File | Baris | Isi |
| :---- | :---- | :---- |
| nodes.csv | 2.114 | Simpul: id, label, kategori (tokoh, lembaga, topik), jumlah\_artikel, wilayah, first\_seen, last\_seen |
| edges.csv | 21.813 | Sisi: source, target, weight (jumlah artikel yang memuat kedua simpul), first\_seen, last\_seen |
| articles.csv | 1.781 | Artikel relevan: article\_id, url, judul, tanggal, bulan, portal, provinsi, n\_simpul |
| mentions.csv | 12.501 | Penyebutan simpul per artikel: article\_id, label, kategori, tanggal, bulan, provinsi |
| metadata.json | 1 | Definisi jaringan, sumber, metode ekstraksi, lisensi, versi pustaka |
| MANIFEST\_SHA256.txt | 5 | Kode SHA-256 tiap file untuk memastikan file tidak berubah |

### **Definisi jaringan**

* Simpul: tokoh (ditulis sebagai jabatan atau kode TOKOH\_xxxxxx), lembaga, dan 14 topik dari kamus kata kunci.  
* Sisi: dua simpul muncul di artikel yang sama. Jaringan tidak berarah dan berbobot.  
* Bobot: jumlah artikel unik yang memuat pasangan simpul tersebut.

### **Sumber dan cara pembuatan**

1. Pengumpulan: ANTARA dan CNN Indonesia lewat GDELT GKG di Google BigQuery, Detik lewat halaman indeks detikKalimantan per tanggal. Teks diambil dengan requests dan Trafilatura, jeda 3 detik per permintaan.  
2. Penyaringan: minimal 80 kata, hapus duplikat, kata kunci karhutla dan nama wilayah Kalimantan. Hasil: 1.781 dari 2.949 artikel kandidat.  
3. Ekstraksi entitas: model cahya/NusaBert-ner-v1.3 dengan skor minimal 0,80. Presisi pada sampel 30 artikel: 54,5% sebelum dibersihkan dan 81,9% setelah dibersihkan.  
4. Penyamaan entitas: aturan pembersihan, kamus alias, pola pemerintah daerah, dan penggabungan unit ke lembaga induk.  
5. Anonimisasi: nama tokoh diganti jabatan atau kode TOKOH\_ (UU No. 27 Tahun 2022). Tokoh tanpa jabatan hanya dipertahankan jika muncul di minimal 2 artikel.  
6. Validasi topik: kamus 14 topik dibandingkan dengan tema GDELT (V2Themes) untuk artikel ANTARA dan CNN Indonesia. Hasilnya ada di folder 6\_validation (t06\_ringkasan.csv dan t06\_topik\_vs\_gdelt.csv).

### **Cara memakai**

Membuka data dengan pandas dan NetworkX:

```py
import pandas as pd
import networkx as nx

nodes = pd.read_csv('nodes.csv')
edges = pd.read_csv('edges.csv')

G = nx.Graph()
for _, r in nodes.iterrows():
    G.add_node(r['id'], label=r['label'], kategori=r['kategori'])
G.add_edges_from(
    (r['source'], r['target'], {'weight': int(r['weight'])})
    for _, r in edges.iterrows()
)
print(G.number_of_nodes(), G.number_of_edges())   # 2114 21813
```

Untuk jaringan per bulan, saring mentions.csv berdasarkan kolom bulan, lalu bentuk ulang pasangan simpul per article\_id.

Mengecek bahwa file tidak berubah:

```
sha256sum -c MANIFEST_SHA256.txt
```

Menjalankan ulang dari awal: notebook ada di folder 3\_notebooks. Urutannya 2\_data\_collection.ipynb, lalu 3\_preprocessing\_ner.ipynb, lalu notebook.ipynb untuk analisis RM1 sampai RM3.

### **Keterbatasan yang diketahui**

* Ko-kemunculan dalam berita tidak membuktikan koordinasi atau hubungan nyata antaraktor.  
* Masih ada penulisan berbeda untuk lembaga yang sama, terutama singkatan dalam kurung, misalnya BPBD Kaltim dan Badan Penanggulangan Bencana Daerah (BPBD) Kaltim. Hasil validasi penyamaan entitas ada di folder 6\_validation.  
* Pada tokoh, sebagian wakil pejabat tergabung ke label pejabat utamanya (misalnya Wakil Gubernur menjadi Gubernur). Detailnya ada di ringkasan validasi.  
* 107 dari 1.781 artikel tidak memiliki simpul topik karena kamus 14 topik belum memuat tema seperti satwa, bantuan, dan kesehatan.  
* Kategori simpul belum membedakan aktor pemerintah dan relawan.  
* Komposisi portal tidak seimbang: Detik 1.039, ANTARA 630, CNN Indonesia 112 artikel.

### **Lisensi**

CC BY 4.0 untuk simpul, sisi, metadata, dan daftar URL. Teks berita tidak termasuk dan hanya disertakan di raw dataset untuk keperluan penilaian.

### **Cara mengutip**

Rahmah, A. A., Ardiansyah, L. M., dan Mahazalfaa, F. D. D. (2026). *Dataset jaringan ko-kemunculan berita karhutla Kalimantan, Agustus sampai Oktober 2026* (Versi v1) \[Dataset\]. Kelompok 6 Analisis Jejaring Sosial, S1 Sains Data, Telkom University.

```
@misc{kelompok6_karhutla_2026,
  author = {Rahmah, Annisa Azzahra and Ardiansyah, Lu'luil Maknun and Mahazalfaa, Farand Diy Dat},
  title  = {Dataset jaringan ko-kemunculan berita karhutla Kalimantan, Agustus sampai Oktober 2026},
  year   = {2026},
  note   = {Versi v1, snapshot 28 November 2026. Kelompok 6 Analisis Jejaring Sosial, S1 Sains Data, Telkom University},
  howpublished = {Dataset}
}
```

---

## **English**

### **Summary**

Co-occurrence network of people, institutions and topics from 1,781 online news articles (ANTARA, CNN Indonesia, Detik) on forest and land fires (karhutla) in Kalimantan, 1 August to 31 October 2026\. The network has 2,114 nodes and 21,813 undirected weighted edges.

### **Files**

| File | Rows | Content |
| :---- | :---- | :---- |
| nodes.csv | 2,114 | Nodes: id, label, kategori (tokoh \= person, lembaga \= institution, topik \= topic), jumlah\_artikel (article count), wilayah (region), first\_seen, last\_seen |
| edges.csv | 21,813 | Edges: source, target, weight (number of articles containing both nodes), first\_seen, last\_seen |
| articles.csv | 1,781 | Relevant articles: article\_id, url, judul (title), tanggal (date), bulan (month), portal, provinsi (province), n\_simpul (node count) |
| mentions.csv | 12,501 | Node mentions per article: article\_id, label, kategori, tanggal, bulan, provinsi |
| metadata.json | 1 | Network definition, sources, extraction method, licence, library versions |
| MANIFEST\_SHA256.txt | 5 | SHA-256 checksum of each file |

### **Network definition**

* Nodes: people (written as their position or an anonymous code TOKOH\_xxxxxx), institutions, and 14 topics from a keyword dictionary.  
* Edges: two nodes appear in the same article. The network is undirected and weighted.  
* Weight: number of unique articles that contain the node pair.

### **Sources and construction**

1. Collection: ANTARA and CNN Indonesia through GDELT GKG on Google BigQuery, Detik through the daily detikKalimantan index pages. Text was fetched with requests and Trafilatura, with a 3-second delay per request.  
2. Filtering: at least 80 words, duplicates removed, karhutla keywords and Kalimantan place names. Result: 1,781 of 2,949 candidate articles.  
3. Entity extraction: cahya/NusaBert-ner-v1.3 with a minimum score of 0.80. Precision on a 30-article sample: 54.5% before cleaning and 81.9% after cleaning.  
4. Entity resolution: cleaning rules, an alias dictionary, local government patterns, and merging units into their parent institution.  
5. Anonymisation: personal names were replaced by positions or TOKOH\_ codes (Indonesian Personal Data Protection Law No. 27/2022). People without a position were kept only if they appear in at least 2 articles.  
6. Topic validation: the 14-topic dictionary was compared with GDELT themes (V2Themes) for ANTARA and CNN Indonesia articles. Results are in the 6\_validation folder (t06\_ringkasan.csv and t06\_topik\_vs\_gdelt.csv).

### **Usage**

Loading the data with pandas and NetworkX:

```py
import pandas as pd
import networkx as nx

nodes = pd.read_csv('nodes.csv')
edges = pd.read_csv('edges.csv')

G = nx.Graph()
for _, r in nodes.iterrows():
    G.add_node(r['id'], label=r['label'], kategori=r['kategori'])
G.add_edges_from(
    (r['source'], r['target'], {'weight': int(r['weight'])})
    for _, r in edges.iterrows()
)
print(G.number_of_nodes(), G.number_of_edges())   # 2114 21813
```

For monthly networks, filter mentions.csv by the bulan (month) column, then rebuild the node pairs per article\_id.

Checking that the files are unchanged:

```
sha256sum -c MANIFEST_SHA256.txt
```

Reproducing from scratch: the notebooks are in the 3\_notebooks folder. Run 2\_data\_collection.ipynb, then 3\_preprocessing\_ner.ipynb, then notebook.ipynb for the RM1 to RM3 analysis.

### **Known limitations**

* Co-occurrence in news does not prove coordination or a real relationship between actors.  
* Some institutions still appear under different spellings, especially abbreviations in brackets, for example BPBD Kaltim and Badan Penanggulangan Bencana Daerah (BPBD) Kaltim. Entity resolution checks are in the 6\_validation folder.  
* Some deputy officials are merged into the label of the main official (for example Wakil Gubernur into Gubernur). Details are in the validation summary.  
* 107 of 1,781 articles have no topic node because the 14-topic dictionary does not yet cover themes such as wildlife, aid and health.  
* Node categories do not yet separate government actors from volunteers.  
* The portal mix is unbalanced: Detik 1,039, ANTARA 630, CNN Indonesia 112 articles.

### **Licence**

CC BY 4.0 for nodes, edges, metadata and the URL list. News text is not redistributed and is included in the raw dataset only for grading purposes.

### **How to cite**

Rahmah, A. A., Ardiansyah, L. M., and Mahazalfaa, F. D. D. (2026). *Co-occurrence network dataset of Kalimantan forest and land fire news, August to October 2026* (Version v1) \[Dataset\]. Group 6, Social Network Analysis, Bachelor of Data Science, Telkom University.

Use the BibTeX entry in the Indonesian section above.

&nbsp;