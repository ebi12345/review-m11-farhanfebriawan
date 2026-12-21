# Review Paper dan GitHub: Klasifikasi Suara Lingkungan (ESC-50)

**Nama:** Farhan Febriawan
**NPM:** 1052600014
**Mata kuliah:** Implementasi AI – Pertemuan 11

---

## Daftar Isi

1. [Permasalahan](#1-permasalahan)
2. [Referensi](#2-referensi)
3. [Metode](#3-metode)
4. [Alur Proses](#4-alur-proses)
5. [Kelebihan](#5-kelebihan)
6. [Keterbatasan](#6-keterbatasan)
7. [Insight](#7-insight)
8. [Uji Coba di Google Colab](#8-uji-coba-di-google-colab)
9. [Sumber](#9-sumber)

---

## 1. Permasalahan

Lingkungan sekitar kita penuh suara, seperti gonggongan anjing, sirene, hujan, ketukan pintu, atau tangisan bayi. Manusia mudah mengenali suara-suara ini, tetapi komputer belum tentu. Jika suara lingkungan bisa dikenali secara otomatis, teknologinya dapat dipakai untuk sistem keamanan rumah, pemantauan kebisingan kota, alat bantu penyandang tunarungu, atau perangkat pintar yang bereaksi terhadap suara tertentu.

Kendala utama penelitian di bidang ini adalah sedikitnya dataset suara lingkungan yang tersedia untuk umum. Paper ESC-50 dibuat untuk menjawab kekurangan tersebut.

**Jenis data:** audio (suara)

## 2. Referensi

| | |
|---|---|
| **Judul paper** | ESC: Dataset for Environmental Sound Classification |
| **Penulis & tahun** | Karol J. Piczak (2015) |
| **Jurnal / konferensi** | Proceedings of the 23rd ACM International Conference on Multimedia (ACM MM 2015), hlm. 1015–1018 |
| **DOI / link paper** | https://doi.org/10.1145/2733373.2806390 |
| **Repositori GitHub** | https://github.com/karolpiczak/ESC-50 |

## 3. Metode

Paper ini memakai **Machine Learning klasik** sebagai pembanding awal (*baseline*). Setiap klip suara diubah menjadi fitur:

- **MFCC** (*Mel-Frequency Cepstral Coefficients*): menggambarkan karakter atau "warna" suara, mirip cara telinga manusia menangkap frekuensi.
- **ZCR** (*Zero-Crossing Rate*): mengukur seberapa sering gelombang suara berganti tanda, sehingga dapat membedakan suara yang kasar atau berisik dari suara yang halus.

Fitur tersebut diklasifikasikan dengan tiga algoritma: **k-NN, SVM, dan Random Forest**. Paper ini juga mengukur kemampuan manusia mengenali suara yang sama sebagai pembanding.

## 4. Alur Proses

1. **Data**
   ESC-50 berisi 2.000 rekaman audio lingkungan berlabel. Setiap klip berdurasi 5 detik, terbagi ke dalam 50 kelas dengan 40 klip per kelas. Kelas-kelas tersebut dikelompokkan ke dalam 5 kategori:

   | Kategori | Contoh kelas |
   |---|---|
   | Hewan | anjing, ayam jago, kucing |
   | Suasana alam dan suara air | hujan, ombak, petir |
   | Suara manusia (non-ucapan) | tangisan bayi, batuk, tepuk tangan |
   | Suara dalam ruangan / rumah tangga | ketukan pintu, jam dinding, mesin cuci |
   | Suara luar ruangan / perkotaan | sirene, klakson mobil, gergaji mesin |

   Penulis juga menyediakan sekitar 250.000 potongan rekaman tanpa label dari Freesound.

2. **Pengumpulan dan penyiapan data**
   Klip dipotong secara manual dari rekaman lapangan publik di Freesound.org. Struktur repositori:

   ```
   ESC-50/
   ├── audio/              # 2.000 file WAV (5 detik, 44,1 kHz, mono)
   │                       # format nama: {FOLD}-{CLIP_ID}-{TAKE}-{TARGET}.wav
   ├── meta/
   │   ├── esc50.csv       # filename, fold, target, category, esc10, src_file, take
   │   └── esc50-human.xlsx  # data eksperimen manusia (crowdsourcing)
   ├── LICENSE
   └── README.md
   ```

3. **Ekstraksi fitur dan pemodelan**
   Setiap klip diubah menjadi fitur MFCC dan ZCR, lalu diklasifikasikan dengan k-NN, SVM, dan Random Forest.

4. **Evaluasi**
   Data disusun dalam **5 fold cross-validation**. Potongan yang berasal dari file sumber yang sama diletakkan di fold yang sama agar tidak terjadi kebocoran data.

   | Metode | Akurasi |
   |---|---|
   | Manusia (crowdsourcing) | 81,30% |
   | Random Forest (MFCC & ZCR) | 44,30% |
   | SVM (MFCC & ZCR) | 39,60% |
   | k-NN (MFCC & ZCR) | 32,20% |
   | CNN (penelitian lanjutan Piczak) | 64,50% |

   > Angka CNN 64,5% berasal dari penelitian lanjutan Piczak, bukan dari paper dataset ini. Angka ditampilkan sebagai pembanding.

## 5. Kelebihan

- **Dataset terbuka dan seimbang.** Setiap kelas berisi tepat 40 klip, sehingga tidak ada kelas yang mendominasi.
- **Pembagian fold sudah disiapkan.** Peneliti lain dapat membandingkan hasil secara adil, dan potongan dari rekaman yang sama tidak tercampur antara data latih dan data uji.
- **Ada pembanding manusia (81,3%).** Terlihat seberapa jauh kemampuan model dibanding manusia.
- **Menjadi tolok ukur (*benchmark*) populer.** Repositori mencatat hasil banyak penelitian lanjutan. Model terbaik saat ini, seperti CLAP (98,25%) dan BEATs (98,10%), adalah model pralatih berbasis transformer.

## 6. Keterbatasan

- **Akurasi baseline masih rendah.** Metode terbaik di paper (Random Forest, 44,3%) jauh di bawah kemampuan manusia (81,3%).
- **Data per kelas sedikit.** Hanya 40 klip per kelas dengan 50 kelas, sehingga model yang rumit mudah mengalami *overfitting*.
- **Satu klip hanya memiliki satu label.** Padahal di dunia nyata beberapa suara sering terdengar bersamaan, misalnya hujan dan petir.
- **Lisensi non-komersial.** ESC-50 memakai lisensi CC BY-NC 3.0 (subset ESC-10 memakai CC BY), sehingga tidak bisa langsung dipakai untuk produk komersial.

## 7. Insight

1. **Cara membagi data sangat penting.** Klip dari rekaman sumber yang sama harus berada di fold yang sama. Jika potongan dari rekaman yang sama masuk ke data latih dan data uji sekaligus, model bisa terlihat akurat hanya karena "mengenali rekamannya", bukan jenis suaranya. Ini sama dengan konsep *data leakage* yang dipelajari di pertemuan sebelumnya.
2. **Dengan data sedikit, pemilihan fitur dan model pralatih lebih menentukan daripada sekadar model yang rumit.** Akurasi naik dari 44% (Random Forest) ke 64,5% (CNN), lalu di atas 95% dengan model pralatih seperti CLAP dan BEATs. Lompatan terbesar datang dari model yang sudah belajar dari data audio dalam jumlah besar. Hal ini sejalan dengan temuan Pertemuan 10: model yang rumit tanpa data yang cukup tidak otomatis lebih baik.

## 8. Uji Coba di Google Colab

**Notebook yang dicoba:** `ESC-Dataset-for-Environmental-Sound-Classification.ipynb`, yaitu notebook eksplorasi data dari penulis paper. Notebook ini menampilkan bentuk suara tiap kelas, mengekstrak fitur MFCC dan ZCR, lalu memvisualisasikan sebaran fiturnya.

**Link notebook:** https://colab.research.google.com/drive/16OsSe6HbvyPre5Up9xjtfm8JwMHfQKt1?usp=sharing

### Hasil

**a. Gelombang suara dan spektrogram per kelas (ESC-10)**

![Gelombang suara dan spektrogram ESC-10](images/1_waveform_spektrogram_esc10.png)

Setiap kotak adalah satu rekaman 5 detik: bagian atas adalah gelombang suara (kekerasan suara terhadap waktu), bagian bawah adalah spektrogram (merah = energi kuat, biru = lemah; bawah = nada rendah, atas = nada tinggi). Setiap kelas punya pola khas: *chainsaw* berupa energi padat dengan garis nada mendatar, *clock_tick* berupa garis tegak yang berulang teratur, dan *crackling_fire* berupa lonjakan acak. Potongan A, B, dan C dari rekaman yang sama (misalnya `1-19898-A/B/C`) terlihat mirip, sehingga harus berada di fold yang sama agar tidak terjadi *data leakage*.

**b. Sebaran fitur MFCC dan ZCR per kelas (ESC-50)**

![Distribusi MFCC dan ZCR per kelas ESC-50](images/2_distribusi_mfcc_zcr_esc50.png)

Boxplot menunjukkan sebaran 13 koefisien MFCC (kiri) dan ZCR (kanan) dari semua rekaman dalam satu kelas. Perbedaan paling jelas terlihat pada MFCC_0 sampai MFCC_3. Contohnya, *airplane* dan *church_bells* memiliki MFCC_1 sangat tinggi dan ZCR rendah (suara dengung bernada stabil), sedangkan *brushing_teeth* dan *chirping_birds* memiliki ZCR lebih tinggi (suara berdesis atau bernada tinggi). Kelas yang bentuk boxplot-nya mirip cenderung sulit dibedakan oleh model.

**c. Tabel fitur per rekaman**

![Tabel fitur clip_features](images/3_tabel_fitur_clip.png)

Setiap rekaman 5 detik diringkas menjadi satu baris berisi 26 angka fitur (rata-rata dan standar deviasi dari 13 koefisien MFCC, serta rata-rata dan standar deviasi ZCR), ditambah label kelas. Untuk ESC-10, tabel ini berukuran 400 baris × 31 kolom. Tabel inilah yang menjadi input bagi algoritma k-NN, SVM, dan Random Forest seperti pada paper.

**d. Visualisasi PCA (ESC-10)**

![PCA fitur ESC-10](images/4_pca_esc10.png)

PCA meringkas 26 fitur menjadi 2 komponen agar dapat digambar, dan kedua komponen ini mewakili **68,4%** variasi data. Beberapa kelas membentuk kelompok yang cukup jelas, misalnya *Sneeze* dan *Crowing rooster* di kiri, serta *Helicopter* dan *Rain* di kanan. Namun banyak kelas yang bercampur, terutama *Crying baby*, *Barking dog*, dan *Ticking clock* di bagian tengah. Hal ini menjelaskan mengapa metode klasik pada paper hanya mencapai akurasi sekitar 44%: dengan fitur sederhana, banyak jenis suara yang masih tumpang tindih.

### Kendala dan Perbaikan

Notebook asli ditulis untuk Python 2 dan versi lama librosa, pandas, serta matplotlib, sehingga perlu beberapa penyesuaian:

| Error | Penyebab | Perbaikan |
|---|---|---|
| `AttributeError: module 'urllib' has no attribute 'urlretrieve'` | Sintaks Python 2, dan repositori `karoldvl/ESC-10` sudah tidak aktif | Mengunduh dari `karolpiczak/ESC-50` dengan `urllib.request.urlretrieve`, lalu mengambil subset ESC-10 dari kolom `esc10` di `meta/esc50.csv` |
| `BadZipFile: File is not a zip file` | File zip rusak atau unggahan belum selesai | Menghapus zip lama lalu mengunduh ulang |
| `ValueError: empty range in randrange(0, 0)` | Notebook mencari file `.ogg` dalam folder per kelas, sedangkan dataset baru berupa `.wav` dalam satu folder `audio/` | Menyusun ulang folder per kelas dan mengganti `.ogg` menjadi `.wav` |
| `SyntaxError: Missing parentheses in call to 'print'` | `print` gaya Python 2 di class `Clip` | Menulis ulang class `Clip` untuk Python 3 dan librosa terbaru (`librosa.load`, `power_to_db`) |
| `AttributeError: ... unexpected keyword argument 'axisbg'` | Parameter matplotlib lama | Mengganti `axisbg` menjadi `facecolor` |
| `'DataFrame' object has no attribute 'append'` | `DataFrame.append` dihapus dari pandas | Mengganti dengan `pd.concat` |
| `KeyError: 0` di grafik scatter | Indeks baris berubah setelah perbaikan `append` | Memakai `.iloc[0]` dan label kelas berbentuk *dictionary* |

## 9. Sumber

1. Piczak, K. J. (2015). ESC: Dataset for Environmental Sound Classification. *Proceedings of the 23rd ACM International Conference on Multimedia*, 1015–1018. https://doi.org/10.1145/2733373.2806390
2. Repositori ESC-50: https://github.com/karolpiczak/ESC-50
