# Analisis Sentimen Mobile Banking Bank BUMN
### Komparasi Support Vector Machine (SVM) dan Naive Bayes

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white)
![Scikit Learn](https://img.shields.io/badge/Scikit--Learn-Machine%20Learning-F7931E?logo=scikitlearn&logoColor=white)
![Status](https://img.shields.io/badge/Project-Research-blue)
![Language](https://img.shields.io/badge/Language-Bahasa%20Indonesia-green)

## 1. Overview

Proyek ini merupakan penelitian analisis sentimen terhadap ulasan pengguna aplikasi mobile banking milik empat Bank BUMN di Indonesia dengan menerapkan pendekatan Machine Learning.

Penelitian ini bertujuan untuk mengidentifikasi kecenderungan sentimen pengguna sekaligus membandingkan performa dua algoritma klasifikasi, yaitu **Support Vector Machine (SVM)** dan **Naive Bayes**, dalam mengklasifikasikan ulasan ke dalam tiga kategori sentimen: positif, netral, dan negatif.

Data penelitian diperoleh melalui proses scraping ulasan pengguna dari Google Play Store. Selanjutnya, data melewati serangkaian tahapan pengolahan teks, mulai dari data cleaning, preprocessing, pelabelan sentimen, balancing data, ekstraksi fitur menggunakan TF-IDF, hingga pemodelan dan evaluasi.

Penelitian ini juga menerapkan prinsip transparansi dan auditabilitas pada setiap tahapan pengolahan data, sehingga perubahan data dapat ditelusuri melalui tabel perbandingan sebelum dan sesudah proses (*Before vs After*).

## 2. Research Objectives

Tujuan utama penelitian ini meliputi:

- Mengumpulkan ulasan pengguna dari empat aplikasi mobile banking Bank BUMN.
- Mengidentifikasi distribusi sentimen pengguna berdasarkan kategori positif, netral, dan negatif.
- Melakukan preprocessing teks untuk meningkatkan kualitas data sebelum pemodelan.
- Menerapkan algoritma Support Vector Machine dan Naive Bayes untuk klasifikasi sentimen.
- Membandingkan performa kedua algoritma berdasarkan metrik evaluasi klasifikasi.
- Mengidentifikasi karakteristik pengalaman dan persepsi pengguna terhadap masing-masing aplikasi mobile banking.

## 3. Research Objects

Penelitian ini menggunakan empat aplikasi mobile banking dari Bank BUMN di Indonesia.

| No. | Aplikasi | Bank |
|---|---|---|
| 1 | BRImo | Bank Rakyat Indonesia |
| 2 | wondr by BNI | Bank Negara Indonesia |
| 3 | Livin' by Mandiri | Bank Mandiri |
| 4 | bale by BTN | Bank Tabungan Negara |

### Data Collection Target

Target pengumpulan data dikonfigurasi sebagai berikut:

| Parameter | Jumlah |
|---|---:|
| Target ulasan per aplikasi | 7.500 |
| Jumlah aplikasi | 4 |
| Total target ulasan | 30.000 |

*Catatan: Angka tersebut merupakan target konfigurasi scraping, bukan jaminan jumlah akhir data setelah proses pengumpulan dan pembersihan.*

## 4. Methodology

Penelitian ini menggunakan pendekatan Natural Language Processing (NLP) dan Supervised Machine Learning.

Alur penelitian terdiri dari beberapa tahapan berikut:

### 4.1 Data Collection

Pengumpulan data dilakukan menggunakan library `google-play-scraper` untuk memperoleh ulasan pengguna dari Google Play Store.

Informasi yang dikumpulkan digunakan untuk kebutuhan analisis, termasuk teks ulasan dan rating pengguna.

### 4.2 Data Cleaning

Tahapan pembersihan data meliputi:

- Menghapus data duplikat.
- Mengidentifikasi dan menangani data kosong.
- Menghapus emoji.
- Menghapus URL.
- Menghapus mention dan hashtag.
- Menghapus karakter khusus dan tanda baca.
- Normalisasi karakter berulang.
- Memvalidasi kembali teks setelah proses cleaning.

### 4.3 Text Preprocessing

Proses preprocessing dilakukan untuk mengubah teks menjadi representasi yang lebih terstruktur.

Tahapannya meliputi:

1. Case Folding.
2. Normalisasi kata tidak baku (*slang normalization*).
3. Tokenization.
4. Stopword Removal.
5. Stemming menggunakan Sastrawi.

### 4.4 Sentiment Labeling

Data dikategorikan menjadi tiga kelas sentimen:

| Label | Kategori | Keterangan |
|---|---|---|
| Positif | Positive | Menunjukkan pengalaman atau persepsi positif. |
| Netral | Neutral | Menunjukkan pernyataan yang cenderung netral. |
| Negatif | Negative | Menunjukkan pengalaman atau persepsi negatif. |

Pelabelan menggunakan kombinasi informasi rating dan analisis kata kunci.

Kelas netral tetap dipertahankan untuk menjaga representasi sentimen yang lebih lengkap.

### 4.5 Data Balancing

Tahapan balancing dilakukan untuk menangani ketidakseimbangan distribusi kelas sentimen sehingga model dapat mempelajari masing-masing kategori dengan lebih proporsional.

### 4.6 Feature Extraction

Ekstraksi fitur menggunakan metode **Term Frequency-Inverse Document Frequency (TF-IDF)** untuk mengubah data teks menjadi representasi numerik yang dapat digunakan oleh algoritma Machine Learning.

### 4.7 Model Development

Dua algoritma klasifikasi digunakan dalam penelitian ini:

**A. Support Vector Machine (SVM)**

Menggunakan implementasi `LinearSVC` dari Scikit-learn untuk membangun model klasifikasi sentimen berbasis hyperplane.

**B. Naive Bayes**

Menggunakan implementasi `ComplementNB`, yaitu varian Naive Bayes yang sesuai untuk klasifikasi teks, termasuk data dengan distribusi kelas yang tidak seimbang.

### 4.8 Model Evaluation

Evaluasi dilakukan untuk mengukur dan membandingkan performa kedua algoritma menggunakan:

- Accuracy
- Precision
- Recall
- F1-Score
- Classification Report
- Confusion Matrix
- Stratified 5-Fold Cross Validation

Hasil evaluasi digunakan untuk mengidentifikasi algoritma yang memberikan performa klasifikasi terbaik pada dataset penelitian.

## 5. Technology Stack

Teknologi dan library yang digunakan dalam penelitian ini:

| Teknologi | Kegunaan |
|---|---|
| Python | Bahasa pemrograman utama |
| Jupyter Notebook | Lingkungan pengembangan dan eksperimen |
| Pandas | Manipulasi dan pengolahan data |
| NumPy | Komputasi numerik |
| Google Play Scraper | Pengumpulan ulasan aplikasi |
| NLTK | Text processing |
| Sastrawi | Stemming bahasa Indonesia |
| Scikit-learn | Machine Learning dan evaluasi model |
| Matplotlib | Visualisasi data |
| Seaborn | Visualisasi statistik |
| WordCloud | Visualisasi frekuensi kata |
| TQDM | Progress monitoring |

## 6. Repository Structure

```text
komparasi_svm-bayes_bank_BUMN/
│
├── hasil_penelitian/
│   └── Hasil pengolahan dan visualisasi penelitian
│
├── sentimen_bumn_transparent.ipynb
│   └── Notebook utama penelitian
│
└── README.md
    └── Dokumentasi repositori
```

## 7. Installation & Setup

### Requirements

Pastikan perangkat telah memiliki:

- Python 3.x
- Jupyter Notebook atau Google Colab
- Git

### Clone Repository

```bash
git clone https://github.com/bondan-star/komparasi_svm-bayes_bank_BUMN.git

cd komparasi_svm-bayes_bank_BUMN
```

### Install Dependencies

Jalankan perintah berikut pada terminal atau cell Jupyter Notebook:

```bash
pip install pandas numpy
pip install google-play-scraper
pip install Sastrawi nltk
pip install tqdm wordcloud
pip install scikit-learn
pip install matplotlib seaborn
```

### Run Notebook

Buka notebook utama:

```bash
jupyter notebook sentimen_bumn_transparent.ipynb
```

Atau buka menggunakan Visual Studio Code maupun Google Colab.

Jalankan setiap cell secara berurutan dari awal hingga akhir agar seluruh tahapan penelitian dapat berjalan dengan benar.

## 8. Research Transparency

Salah satu aspek utama penelitian ini adalah penerapan prinsip transparansi dalam pengolahan data.

Setiap tahapan utama dilengkapi dengan:

- Ringkasan proses pengolahan.
- Jumlah data sebelum dan sesudah transformasi.
- Persentase perubahan data.
- Perbandingan data sebelum dan sesudah (*Before vs After*).
- Contoh data yang mengalami perubahan.

Pendekatan tersebut bertujuan agar setiap tahapan penelitian dapat diperiksa dan direproduksi dengan lebih mudah.

## 9. Research Outputs

Notebook menghasilkan sejumlah artefak penelitian yang digunakan untuk analisis dan dokumentasi, antara lain:

| Output | Keterangan |
|---|---|
| `data_processed.csv` | Data setelah preprocessing |
| `data_labeled.csv` | Data setelah pelabelan sentimen |
| `data_balanced.csv` | Data setelah balancing |
| `dataset_final.csv` | Dataset final untuk pemodelan |
| `hasil_komparasi.csv` | Hasil perbandingan performa model |
| `distribusi_sentimen.png` | Visualisasi distribusi sentimen |
| `cm_svm.png` | Confusion Matrix SVM |
| `cm_nb.png` | Confusion Matrix Naive Bayes |
| `komparasi_model.png` | Visualisasi komparasi model |
| `wordcloud.png` | Visualisasi WordCloud |
| `analisis_per_aplikasi.png` | Analisis sentimen per aplikasi |

## 10. Limitations

Beberapa hal yang perlu diperhatikan dalam penelitian ini:

- Data penelitian berasal dari ulasan Google Play Store dan tidak mewakili seluruh pengguna aplikasi.
- Pelabelan berbasis rating dan kata kunci memiliki keterbatasan dalam memahami konteks serta sarkasme.
- Hasil klasifikasi bergantung pada kualitas data dan tahapan preprocessing.
- Performa model pada penelitian ini tidak secara otomatis menggambarkan performa pada data di luar dataset penelitian.

## 11. Disclaimer

This repository is intended for educational, research, and analytical purposes.

Data yang digunakan berasal dari ulasan publik Google Play Store. Penelitian ini tidak berafiliasi, disponsori, atau mewakili pihak Bank Rakyat Indonesia, Bank Negara Indonesia, Bank Mandiri, maupun Bank Tabungan Negara.

Seluruh hasil analisis merupakan hasil eksperimen berdasarkan dataset dan metode yang digunakan dalam penelitian.

## 12. Author & Repository

**GitHub:** [bondan-star](https://github.com/bondan-star)

**Repository:** [komparasi_svm-bayes_bank_BUMN](https://github.com/bondan-star/komparasi_svm-bayes_bank_BUMN)

---

*Developed for academic research and machine learning experimentation.*
