# Langkah Menjalankan Notebook Secara Step-by-Step

Dokumen ini menjelaskan urutan menjalankan `tempo_updated.ipynb` secara runut dan detail. Dokumen ini cocok dipakai untuk belajar alur notebook, latihan presentasi, dan menjelaskan proses ke dosen.

## Tujuan Dokumen

Dengan mengikuti langkah di bawah, kamu akan memahami:

- bagian mana yang harus dijalankan terlebih dahulu,
- fungsi tiap cell utama di notebook,
- output yang dihasilkan di setiap tahap,
- kapan perlu menjalankan seluruh pipeline,
- kapan cukup memakai file pickle agar lebih cepat.

## Gambaran Umum Alur

Secara besar, notebook ini dibagi menjadi tiga proses utama:

1. `Scraping`
   Mengambil artikel dari daftar URL pada file Excel.
2. `Indexing`
   Membersihkan dokumen, membangun vocabulary, thesaurus, dan indeks TF-IDF.
3. `Searching`
   Menerima query lalu mencari dokumen yang paling relevan.

## Langkah Lengkap

### Step 1. Buka notebook di Google Colab

Buka file `tempo_updated.ipynb` di Google Colab.

Pastikan yang dibuka adalah notebook utama yang sudah dirapikan, bukan notebook versi lama yang masih berisi banyak eksperimen terpisah.

Tujuan:
- memastikan kamu menjalankan notebook yang alurnya sudah runtut,
- menghindari bingung karena cell lama yang tidak lagi dipakai.

### Step 2. Jalankan cell install library

Jalankan cell instalasi library di bagian awal notebook.

Library yang dipasang:
- `sastrawi`
- `openpyxl`

Fungsinya:
- `sastrawi` untuk stopword removal dan stemming bahasa Indonesia,
- `openpyxl` untuk membaca dan menulis file Excel.

Kalau step ini tidak dijalankan, kemungkinan akan muncul error ketika import atau saat menyimpan hasil ke Excel.

### Step 3. Jalankan cell import libraries

Jalankan cell yang berisi semua import.

Beberapa library penting beserta fungsinya:
- `pandas` untuk baca Excel/CSV dan mengolah data tabular,
- `requests` untuk mengambil halaman web,
- `BeautifulSoup` untuk membaca HTML,
- `Sastrawi` untuk preprocessing bahasa Indonesia,
- `sklearn` untuk TF-IDF dan cosine similarity,
- `pickle` untuk menyimpan object Python,
- `os` untuk mengatur folder dan path.

Tujuan:
- menyiapkan semua komponen yang dibutuhkan oleh cell-cell berikutnya.

### Step 4. Mount Google Drive

Jalankan cell:

```python
drive.mount('/content/drive')
```

Tujuan:
- memberi akses Colab ke file di Google Drive,
- membaca file input dari Drive,
- menyimpan semua hasil ke Drive.

Kalau belum mount, path seperti `/content/drive/...` tidak akan bisa dipakai.

### Step 5. Jalankan cell konfigurasi path

Cell ini mendefinisikan lokasi file dan folder utama, misalnya:
- file Excel daftar URL,
- file hasil crawling,
- folder `corpus`,
- folder `pickle`,
- folder `result`.

Tujuan:
- memusatkan semua pengaturan lokasi file di satu tempat,
- mempermudah perubahan lokasi jika nanti dibutuhkan,
- membuat notebook lebih rapi dan konsisten.

Di tahap ini notebook juga membuat folder output secara otomatis jika belum ada.

### Step 6. Jalankan cell pembacaan URL dari Excel

Notebook membaca file Excel:

`URL Tempo Sistem Temu Kembali.xlsx`

Lalu sistem:
- mengambil kolom `URL`,
- menghapus data kosong,
- merapikan spasi,
- menyaring hanya link valid yang diawali `http`.

Output dari tahap ini:
- variabel `urls`,
- total jumlah URL,
- contoh beberapa URL pertama.

Tujuan:
- menyiapkan daftar artikel yang akan discrape.

### Step 7. Jalankan cell fungsi scraping Tempo

Pada tahap ini belum ada scraping yang dijalankan. Cell ini hanya mendefinisikan fungsi `scrape_tempo_article(url)`.

Fungsi ini bertugas:
- mengirim request ke halaman artikel,
- membaca HTML dengan BeautifulSoup,
- mengambil judul artikel,
- mengambil tanggal artikel,
- mengambil isi artikel,
- mengembalikan hasilnya sebagai dictionary.

Output fungsi untuk satu artikel kira-kira seperti ini:

```python
{
    'URL': url,
    'Judul': judul,
    'Tanggal': tanggal,
    'Kalimat': kalimat
}
```

Tujuan:
- membungkus logika scraping agar lebih rapi dan mudah dipanggil berulang kali.

### Step 8. Jalankan cell proses scraping

Di tahap ini scraping benar-benar dilakukan.

Yang terjadi:
- notebook melakukan loop pada seluruh URL di `urls`,
- setiap URL diproses oleh `scrape_tempo_article(url)`,
- hasilnya ditambahkan ke list `results`,
- kalau terjadi error, sistem tetap menyimpan baris kosong agar proses tidak berhenti total,
- ada jeda antar request agar lebih aman.

Output:
- `results`
- `df_crawl`

Tujuan:
- membentuk dataset hasil crawling artikel Tempo.

### Step 9. Jalankan cell simpan hasil crawling

Setelah scraping selesai, hasilnya disimpan ke:
- file CSV,
- file Excel.

Tujuan:
- menyimpan hasil crawling agar tidak perlu mengulang scraping,
- mempermudah pengecekan hasil secara manual,
- menyediakan dataset yang bisa dipakai ulang untuk tahap indexing.

Biasanya file yang dihasilkan:
- `hasil_crawling_tempo.csv`
- `hasil_crawling_tempo.xlsx`

### Step 10. Pilih sumber dataset untuk indexing

Di notebook ada dua cell pilihan. Jalankan salah satu saja.

#### Opsi A
Pakai file preprocessing lama.

#### Opsi B
Pakai hasil crawling terbaru.

Tujuan:
- menentukan dokumen mana yang akan masuk ke proses indexing.

Output:
- variabel `paper`

Kalau ingin konsisten dengan hasil crawling sendiri, biasanya gunakan Opsi B. Kalau tugas mengharuskan memakai dataset preprocessing tertentu, gunakan Opsi A.

### Step 11. Jalankan cell preprocessing dokumen

Ini salah satu bagian terpenting.

Pada tiap dokumen, sistem akan:
- mengambil isi teks,
- mengubah semua huruf menjadi lowercase,
- menghapus tanda baca,
- menghapus stopword,
- melakukan stemming,
- menggabungkan hasil token kembali menjadi teks bersih.

Dari sini dihasilkan dua komponen penting:
- `processed_paper`
- `words`

Penjelasan:
- `processed_paper` adalah dokumen yang sudah dibersihkan,
- `words` adalah daftar kata unik dari seluruh korpus hasil preprocessing.

Tujuan:
- mengurangi noise,
- menyatukan variasi kata,
- menyiapkan data agar siap diindeks.

### Step 12. Jalankan cell simpan hasil preprocessing

Setelah preprocessing selesai, `processed_paper` disimpan ke:
- Excel
- pickle

Output:
- `corpus/processed_paper.xlsx`
- `pickle/processed_paper.pkl`

Fungsi masing-masing:
- Excel untuk dibaca dan dicek manual,
- pickle untuk dipakai ulang oleh program tanpa preprocess lagi.

Ini mengikuti gaya dokumentasi kerja yang mirip dengan dosenmu.

### Step 13. Jalankan cell simpan vocabulary words

Daftar kata unik `words` disimpan ke:
- Excel
- pickle

Output:
- `corpus/words.xlsx`
- `pickle/words.pkl`

Tujuan:
- melihat vocabulary hasil preprocessing,
- menyiapkan sumber kata untuk pembuatan thesaurus,
- menyimpan vocabulary agar dapat dipakai ulang.

### Step 14. Jalankan cell generate atau load thesaurus

Di tahap ini notebook akan mengecek apakah file `thesaurus.pkl` sudah ada.

#### Jika sudah ada
Notebook akan langsung melakukan `load`.

#### Jika belum ada
Notebook akan:
- melakukan loop pada semua kata di `words`,
- mengirim kata ke `sinonimkata.com`,
- mengambil daftar sinonim dari HTML,
- menyusun dictionary `thesaurus`.

Contoh isi `thesaurus`:

```python
thesaurus['mahasiswa'] = ['mahasiswa', 'pelajar', 'siswa']
```

Tujuan:
- membentuk basis sinonim untuk query expansion,
- menghemat waktu dengan memanfaatkan pickle jika thesaurus sudah tersedia.

### Step 15. Jalankan cell simpan thesaurus

Setelah thesaurus tersedia, hasilnya disimpan ke:
- Excel
- pickle

Output:
- `corpus/thesaurus.xlsx`
- `pickle/thesaurus.pkl`

Tujuan:
- Excel untuk inspeksi manual,
- pickle untuk penggunaan ulang saat query expansion.

### Step 16. Jalankan cell buat index TF-IDF dan simpan pickle

Di tahap ini sistem membangun representasi numerik dokumen.

Yang dilakukan:
- membuat `vectorizer`,
- mengubah `processed_paper` menjadi `tfidf_matrix`,
- menyimpan hasil ke pickle.

Output:
- `pickle/vectorizer.pkl`
- `pickle/tfidf_matrix.pkl`

Tujuan:
- membentuk indeks dokumen berbasis TF-IDF,
- menyiapkan dokumen agar bisa dibandingkan dengan query.

### Step 17. Alternatif: load pickle jika sudah pernah run sebelumnya

Kalau semua tahap preprocessing, thesaurus, dan indexing sudah pernah dilakukan, kamu bisa melewati Step 11 sampai Step 16 dan langsung memakai cell load pickle.

Cell ini akan memuat:
- `processed_paper`
- `words`
- `thesaurus`
- `vectorizer`
- `tfidf_matrix`

Tujuan:
- mempercepat demo atau pengujian,
- menghindari proses preprocessing dan indexing berulang.

### Step 18. Jalankan cell utility preprocessing query

Cell ini mendefinisikan fungsi untuk membersihkan query.

Prosesnya sama seperti preprocessing dokumen:
- lowercase,
- hapus tanda baca,
- hapus stopword,
- stemming.

Tujuan:
- membuat format query konsisten dengan dokumen.

### Step 19. Jalankan cell utility query expansion

Di bagian ini didefinisikan fungsi untuk:
- membersihkan kandidat sinonim,
- mengambil sinonim dari thesaurus,
- membentuk beberapa variasi query.

Contoh:
- query awal `mahasiswa`
- sistem bisa menghasilkan query-query lain berdasarkan sinonim yang tersedia

Tujuan:
- memperluas jangkauan pencarian,
- meningkatkan peluang menemukan dokumen relevan.

### Step 20. Jalankan cell utility search

Cell ini mendefinisikan fungsi pencarian utama.

Yang dilakukan:
- query diubah ke bentuk vektor TF-IDF,
- similarity dihitung terhadap semua dokumen,
- dokumen dengan similarity positif diambil,
- hasil diurutkan berdasarkan skor tertinggi.

Tujuan:
- menghasilkan ranking dokumen paling relevan terhadap query.

### Step 21. Jalankan cell utility display dan export

Cell ini mendefinisikan fungsi untuk:
- membuat preview isi dokumen,
- memberi highlight pada kata yang cocok,
- menampilkan tabel hasil pencarian,
- mengekspor hasil ke Excel.

Tujuan:
- membuat output lebih mudah dibaca,
- mempermudah dokumentasi hasil uji.

### Step 22. Jalankan cell fungsi pencarian utama

Fungsi utama yang dipakai adalah:

```python
jalankan_pencarian(init_query, top_n=5, simpan_excel=True)
```

Fungsi ini menggabungkan:
- preprocessing query,
- pencarian tanpa query expansion,
- pencarian dengan query expansion,
- tampilan hasil,
- ekspor hasil ke Excel.

Tujuan:
- mempermudah demo dan pengujian dalam satu pemanggilan fungsi.

### Step 23. Jalankan cell uji satu query

Contoh:

```python
jalankan_pencarian('mahasiswa')
```

Yang akan ditampilkan:
- hasil pencarian tanpa expansion,
- hasil pencarian dengan expansion,
- perbandingan jumlah dan ranking hasil.

Tujuan:
- menguji satu keyword secara fokus,
- cocok dipakai saat presentasi.

### Step 24. Jalankan cell uji banyak query

Kalau ingin mencoba beberapa query sekaligus, gunakan daftar query seperti:

```python
daftar_query = ['mahasiswa', 'prabowo', 'indonesia']
```

Kemudian notebook akan menjalankan pencarian untuk setiap query.

Tujuan:
- mengotomatisasi pengujian beberapa keyword,
- menghasilkan banyak hasil pencarian sekaligus.

### Step 25. Cek hasil akhir di Google Drive

Setelah semua proses selesai, cek file output pada Google Drive.

Beberapa hasil yang biasanya muncul:
- hasil crawling CSV dan Excel,
- `corpus/processed_paper.xlsx`,
- `corpus/words.xlsx`,
- `corpus/thesaurus.xlsx`,
- file pickle,
- file hasil pencarian di folder `result`.

Tujuan:
- memastikan seluruh tahapan berhasil,
- menyediakan bukti proses dan output untuk dokumentasi tugas.

## Urutan Paling Aman untuk Menjalankan dari Nol

Kalau ingin menjalankan semuanya dari awal, urutan paling aman adalah:

1. Install libraries
2. Import libraries
3. Mount Google Drive
4. Konfigurasi path
5. Baca URL dari Excel
6. Definisikan fungsi scraping
7. Jalankan scraping
8. Simpan hasil crawling
9. Pilih dataset untuk indexing
10. Preprocessing dokumen
11. Simpan `processed_paper`
12. Simpan `words`
13. Generate atau load `thesaurus`
14. Simpan `thesaurus`
15. Buat index TF-IDF
16. Definisikan utility preprocessing query
17. Definisikan utility query expansion
18. Definisikan utility search
19. Definisikan utility display
20. Jalankan fungsi pencarian

## Urutan Cepat untuk Demo Presentasi

Kalau semua pickle sudah ada dan kamu hanya ingin mendemonstrasikan pencarian:

1. Install libraries
2. Import libraries
3. Mount Google Drive
4. Konfigurasi path
5. Load pickle
6. Jalankan utility preprocessing query
7. Jalankan utility query expansion
8. Jalankan utility search
9. Jalankan utility display
10. Jalankan `jalankan_pencarian(...)`

Cara ini lebih hemat waktu karena tidak perlu mengulang scraping, preprocessing, dan indexing.

## Ringkasan Peran Output Utama

### `processed_paper`
- hasil dokumen yang sudah dibersihkan,
- dipakai untuk pembentukan TF-IDF.

### `words`
- daftar kata unik hasil preprocessing,
- dipakai untuk membangun thesaurus.

### `thesaurus`
- kamus kata dan sinonim,
- dipakai untuk query expansion.

### `vectorizer`
- objek TF-IDF vectorizer,
- dipakai untuk mengubah query ke bentuk vektor.

### `tfidf_matrix`
- matriks TF-IDF dokumen,
- dipakai dalam perhitungan cosine similarity.

## Penutup

Kalau ingin cepat memahami notebook ini, jangan hafal syntax dulu. Fokus dulu pada urutan prosesnya:

1. ambil data,
2. bersihkan data,
3. simpan hasil antara,
4. bangun indeks,
5. proses query,
6. cari dokumen,
7. tampilkan hasil.

Kalau alurnya sudah paham, biasanya detail kodenya akan jauh lebih mudah diingat.
