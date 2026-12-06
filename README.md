# Analisis Perbandingan Topic Modeling Menggunakan LDA dan BERTopic pada Dataset IndoNews

**Mata Kuliah:** Text Analytics\
**Nama:** Ansharil Aufar\
**NIM:** 25917040\
**Universitas:** Universitas Islam Indonesia

## Deskripsi Proyek

Proyek ini membahas penerapan dan perbandingan dua metode _topic
modeling_, yaitu **Latent Dirichlet Allocation (LDA)** dan **BERTopic**,
pada kumpulan artikel berita berbahasa Indonesia dari dataset IndoNews.

Tujuan utama proyek adalah menemukan tema-tema yang muncul dalam
kumpulan berita, menginterpretasikan topik yang dihasilkan, serta
membandingkan hasil kedua metode menggunakan **Coherence Score (C_V)**
dan **Topic Diversity**.

## Dataset

- **Nama dataset:** JakartaResearch/IndoNews
- **Sumber:** [Hugging Face --
  JakartaResearch/IndoNews](https://huggingface.co/datasets/jakartaresearch/indonews)
- **Berkas yang digunakan:** `train.csv` dan `validation.csv`
- **Kolom utama:** `text` (isi artikel) dan `label` (kategori berita)

Dataset dimuat dari berkas CSV, kemudian data training dan validation
digabungkan. Setelah pemeriksaan dan penghapusan artikel duplikat
berdasarkan kolom `text`, dataset yang digunakan dalam eksperimen berisi
**8.467 artikel**.

Distribusi kategori setelah deduplikasi:

Kategori Jumlah artikel

---

bola 2.935
news 2.696
bisnis 1.853
tekno 784
otomotif 199
**Total** **8.467**

Kolom `label` digunakan untuk eksplorasi distribusi kategori. Pemodelan
topik dilakukan terhadap teks artikel.

## Alur Pengerjaan

1.  **Memuat dataset** -- membaca data training dan validation, lalu
    menggabungkannya.
2.  **Pemeriksaan data** -- memeriksa nilai kosong, duplikasi,
    distribusi kategori, dan contoh artikel.
3.  **Deduplikasi** -- menghapus artikel duplikat berdasarkan teks
    dengan mempertahankan kemunculan pertama.
4.  **Exploratory Data Analysis (EDA)** -- menghitung panjang artikel
    dalam karakter dan jumlah kata serta memvisualisasikan
    distribusinya.
5.  **Preprocessing teks** -- melakukan case folding, menghapus URL dan
    email, menghapus angka/karakter nonhuruf, merapikan spasi,
    tokenisasi, dan stopword removal bahasa Indonesia menggunakan
    Sastrawi.
6.  **Pemodelan LDA** -- membangun dictionary dan corpus Bag of Words,
    menguji beberapa jumlah topik, lalu memilih model berdasarkan
    Coherence Score.
7.  **Pemodelan BERTopic** -- membentuk embedding dokumen, mereduksi
    dimensi menggunakan UMAP, melakukan clustering menggunakan HDBSCAN,
    dan menghasilkan representasi topik.
8.  **Interpretasi topik** -- meninjau kata-kata teratas dan memberikan
    label interpretatif pada topik.
9.  **Evaluasi dan perbandingan** -- menghitung Coherence Score dan
    Topic Diversity serta membandingkan hasil kedua metode.
10. **Kesimpulan dan saran** -- merangkum hasil eksperimen dan peluang
    pengembangan berikutnya.

## Metode dan Konfigurasi

### 1. Latent Dirichlet Allocation (LDA)

LDA membentuk topik berdasarkan distribusi kata dalam dokumen
menggunakan representasi Bag of Words.

Konfigurasi eksperimen pada notebook: - Kandidat jumlah topik (`K`): 3,
4, 5, dan 6. - `random_state`: 42. - `passes`: 3. - `iterations`: 30. -
`alpha`: `symmetric`. - Evaluasi pemilihan jumlah topik: Coherence Score
dengan metrik `c_v`. - Penyaringan vocabulary: `no_below=5` dan
`no_above=0.5`.

Model terbaik pada eksperimen ini adalah **K = 6**.

### 2. BERTopic

BERTopic menggunakan embedding semantik dokumen untuk menemukan kelompok
artikel dengan konteks yang serupa.

Konfigurasi pada notebook: - Sentence Transformer:
`paraphrase-multilingual-MiniLM-L12-v2`. - Ukuran embedding yang
dihasilkan: 384 dimensi. - UMAP: - `n_neighbors=15` - `n_components=5` -
`min_dist=0.0` - `metric="cosine"` - `random_state=42` - HDBSCAN: -
`min_cluster_size=30` - `metric="euclidean"` -
`cluster_selection_method="eom"` - `prediction_data=True`

Dokumen yang tidak masuk ke cluster ditandai sebagai outlier dengan ID
topik `-1`.

## Hasil Eksperimen

### Perbandingan metrik

Aspek evaluasi LDA BERTopic

---

Jumlah topik 6 55
Coherence Score (C_V) 0,5265 0,8001
Topic Diversity 0,8000 0,8327
Jumlah dokumen 8.467 8.467
Jumlah outlier -- 1.838
Proporsi outlier -- 21,71%

**Catatan jumlah topik BERTopic:** 55 topik berarti Topic 0 sampai Topic 54. Outlier dengan ID `-1` tidak dihitung sebagai topik.

### Hasil LDA

Eksperimen LDA menguji empat kandidat jumlah topik:

    Jumlah topik (K)   Coherence Score

---

                   3            0,4863
                   4            0,4102
                   5            0,5197
                   6        **0,5265**

Model dengan enam topik memperoleh Coherence Score tertinggi pada
kandidat yang diuji. Topik LDA diinterpretasikan sebagai tema peristiwa
sosial dan masyarakat, sepak bola Indonesia, sepak bola internasional,
ekonomi dan keuangan, teknologi dan smartphone, serta politik dan
pemerintahan.

### Hasil BERTopic

BERTopic menemukan **55 topik** (Topic 0--54). Berdasarkan hasil
clustering: - Total artikel: 8.467. - Artikel yang masuk ke topik:
6.629. - Artikel outlier: 1.838. - Proporsi outlier: 21,71%.

Topik yang ditemukan mencakup tema yang beragam, antara lain sepak bola,
politik, ekonomi, teknologi, otomotif, transportasi, pertanian,
kriminalitas, pendidikan, kesehatan, lingkungan, pariwisata, dan
olahraga.

Label topik merupakan interpretasi berdasarkan kata-kata representatif
yang dihasilkan model, bukan label resmi dari dataset.

## Interpretasi Perbandingan

Pada eksperimen ini, BERTopic memperoleh Coherence Score dan Topic
Diversity lebih tinggi daripada LDA. Hal tersebut menunjukkan bahwa,
berdasarkan dua metrik yang digunakan, BERTopic menghasilkan topik
dengan koherensi kata dan keberagaman kata yang lebih tinggi pada
dataset ini.

BERTopic juga menghasilkan lebih banyak topik sehingga tema berita dapat
terlihat lebih spesifik. Namun, sebanyak 21,71% dokumen menjadi outlier
dan tidak dimasukkan ke dalam cluster. LDA menghasilkan jumlah topik
yang lebih sedikit dan tidak menggunakan mekanisme outlier seperti
clustering HDBSCAN.

Perbandingan ini merupakan hasil pada dataset dan konfigurasi eksperimen
yang digunakan. Perbedaan jumlah topik dan karakteristik kedua algoritma
perlu dipertimbangkan saat menafsirkan hasil; nilai metrik yang lebih
tinggi tidak berarti satu metode selalu lebih unggul untuk semua dataset
atau tujuan analisis.
