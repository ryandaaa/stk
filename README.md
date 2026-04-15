# Sistem Temu Kembali Informasi Artikel Tempo

Proyek ini merupakan implementasi sistem temu kembali informasi berbasis teks untuk artikel berita Tempo. Sistem dibangun di Google Colab dengan pendekatan `TF-IDF` dan `Cosine Similarity`, serta dilengkapi fitur `Query Expansion` berbasis sinonim bahasa Indonesia untuk meningkatkan cakupan pencarian.

Repositori ini memuat notebook utama, dataset pendukung, serta dokumentasi ringkas yang membantu memahami alur scraping, preprocessing, indexing, dan pencarian dokumen.

## Tujuan Proyek

Tujuan utama proyek ini adalah membangun sistem yang dapat:

- mengambil artikel berita dari daftar URL yang telah disiapkan,
- membersihkan dan menormalkan teks artikel,
- mengubah dokumen menjadi representasi numerik menggunakan TF-IDF,
- menerima query pengguna dan mencari dokumen yang paling relevan,
- membandingkan hasil pencarian tanpa dan dengan query expansion.

## Fitur Utama

- Scraping artikel Tempo dari file Excel berisi daftar URL.
- Preprocessing teks bahasa Indonesia menggunakan `Sastrawi`.
- Pembuatan indeks dokumen dengan `TfidfVectorizer`.
- Perhitungan relevansi dokumen dengan `Cosine Similarity`.
- Query Expansion menggunakan sinonim dari thesaurus.
- Ekspor hasil crawling dan hasil pencarian ke file Excel.
- Penyimpanan artefak indexing ke file `pickle` agar proses dapat digunakan ulang.

## Metode yang Digunakan

### 1. Web Scraping

Sistem mengambil data artikel dari URL yang tersimpan di file Excel. Dari setiap halaman artikel, sistem mengekstrak:

- URL
- Judul artikel
- Tanggal publikasi
- Isi artikel

### 2. Preprocessing Teks

Sebelum dilakukan indexing, teks dibersihkan melalui beberapa tahap:

- konversi ke huruf kecil,
- penghapusan tanda baca,
- stopword removal,
- stemming bahasa Indonesia.

Tahap ini bertujuan untuk mengurangi noise dan menyamakan bentuk kata agar pencarian menjadi lebih konsisten.

### 3. TF-IDF

Dokumen hasil preprocessing diubah menjadi vektor numerik dengan metode `Term Frequency - Inverse Document Frequency (TF-IDF)`. Representasi ini digunakan untuk mengukur kepentingan kata di dalam dokumen relatif terhadap seluruh korpus.

### 4. Query Expansion

Untuk memperluas cakupan pencarian, query pengguna dapat dikembangkan menggunakan sinonim. Dengan pendekatan ini, sistem tidak hanya mencari berdasarkan kata asli dari query, tetapi juga berdasarkan kata-kata yang memiliki makna serupa.

### 5. Cosine Similarity

Kemiripan antara query dan dokumen dihitung menggunakan `Cosine Similarity`. Hasil akhir berupa ranking dokumen yang diurutkan berdasarkan skor relevansi tertinggi.

## Alur Sistem

Secara umum, pipeline proyek ini berjalan sebagai berikut:

1. Membaca daftar URL artikel dari file Excel di Google Drive.
2. Melakukan scraping terhadap setiap URL artikel.
3. Menyimpan hasil crawling ke file CSV dan Excel.
4. Memuat dataset dokumen untuk proses indexing.
5. Melakukan preprocessing teks.
6. Membangun thesaurus dan indeks TF-IDF.
7. Menyimpan hasil preprocessing dan indexing ke file `pickle`.
8. Memproses query pengguna.
9. Menjalankan pencarian tanpa dan dengan query expansion.
10. Menampilkan serta mengekspor hasil pencarian.

## Struktur File

Berikut beberapa file utama pada repositori ini:

- [tempo_updated.ipynb](/home/ryanda/project/stk/tempo_updated.ipynb)  
  Notebook utama yang telah dirapikan untuk alur scraping, indexing, dan searching di Google Colab.

- [tempo.ipynb](/home/ryanda/project/stk/tempo.ipynb)  
  Versi notebook sebelumnya.

- [indexingTempo.ipynb](/home/ryanda/project/stk/indexingTempo.ipynb)  
  Notebook pendukung yang berkaitan dengan indexing.

- [penjelasan_notebook_tempo.md](/home/ryanda/project/stk/penjelasan_notebook_tempo.md)  
  Dokumentasi pembelajaran untuk memahami alur notebook dan persiapan presentasi.

- `[Preprocessing] Tugas 2 - Crawling & Pre-processing Kelompok XYZ.xlsx - Kalimat.csv`  
  Dataset CSV hasil preprocessing yang dapat digunakan sebagai sumber dokumen untuk indexing.

## Kebutuhan

Project ini dijalankan di Google Colab dengan Python 3. Library utama yang digunakan:

- `pandas`
- `requests`
- `beautifulsoup4`
- `sastrawi`
- `scikit-learn`
- `numpy`
- `openpyxl`
- `tqdm`

Pada notebook utama, sebagian dependency sudah dipasang langsung melalui cell instalasi.

## Cara Menjalankan

### Menjalankan di Google Colab

1. Buka notebook [tempo_updated.ipynb](/home/ryanda/project/stk/tempo_updated.ipynb) di Google Colab.
2. Jalankan cell instalasi library.
3. Mount Google Drive.
4. Pastikan file berikut tersedia di Google Drive:
   `URL Tempo Sistem Temu Kembali.xlsx`
5. Jalankan bagian konfigurasi path.
6. Jalankan cell pembacaan URL dari Excel.
7. Jalankan scraping artikel.
8. Simpan hasil crawling.
9. Pilih salah satu sumber dataset untuk indexing:
   file preprocessing lama atau hasil crawling baru.
10. Jalankan preprocessing, pembentukan thesaurus, dan indexing TF-IDF.
11. Jalankan fungsi pencarian untuk query yang diinginkan.

### Opsi Penggunaan Pickle

Jika proses preprocessing dan indexing sudah pernah dijalankan, pengguna dapat langsung memuat file `pickle` tanpa mengulang proses dari awal. Ini membantu mempercepat eksekusi notebook pada penggunaan berikutnya.

## Input dan Output

### Input

- File Excel berisi daftar URL artikel Tempo.
- Dataset dokumen hasil crawling atau file preprocessing.
- Query pencarian dari pengguna.

### Output

- File hasil crawling dalam format CSV dan Excel.
- File `pickle` berisi artefak preprocessing dan indexing.
- Tabel hasil pencarian di notebook.
- File Excel hasil pencarian untuk setiap query.

## Keunggulan Pendekatan

- Alur kerja sederhana dan mudah dipahami.
- Cocok untuk demonstrasi konsep dasar information retrieval.
- Mendukung bahasa Indonesia melalui preprocessing dengan `Sastrawi`.
- Query expansion membuat sistem lebih fleksibel terhadap variasi kata.
- Hasil dapat didokumentasikan langsung melalui file ekspor.

## Keterbatasan

- Bergantung pada struktur HTML situs sumber saat scraping.
- Query expansion masih bergantung pada ketersediaan sinonim dari sumber eksternal.
- Relevansi hasil sangat dipengaruhi kualitas preprocessing dan korpus dokumen.
- Implementasi masih berbasis notebook, sehingga belum berbentuk aplikasi produksi.

## Pengembangan Lanjutan

Beberapa pengembangan yang dapat dilakukan ke depan:

- menambahkan evaluasi performa sistem dengan metrik IR seperti precision dan recall,
- memperluas sumber dokumen ke lebih dari satu portal berita,
- membangun antarmuka pencarian berbasis web,
- menyimpan indeks dalam format yang lebih terstruktur,
- menambahkan filtering hasil berdasarkan topik atau tanggal.

## Ringkasan Singkat

Proyek ini menunjukkan implementasi sistem temu kembali informasi berita berbahasa Indonesia dengan alur lengkap mulai dari pengambilan data, preprocessing, indexing, hingga pencarian dokumen. Dengan tambahan query expansion, sistem memiliki kemampuan yang lebih baik dalam menangani variasi kata pada query pengguna.

## Penulis

Disusun untuk kebutuhan pembelajaran dan presentasi proyek Sistem Temu Kembali Informasi.
