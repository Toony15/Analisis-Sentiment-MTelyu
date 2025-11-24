# Analisis-Sentiment-MTelyu
Proyek ini bertujuan untuk melakukan analisis sentimen terhadap ulasan pengguna aplikasi MyTelU. Model yang digunakan adalah Support Vector Machine (SVM) dengan pendekatan TF-IDF untuk ekstraksi fitur teks. Proyek ini meliputi proses lengkap mulai dari data preprocessing, EDA, pelabelan, training.
Proyek ini dibuat untuk memenuhi tugas besar Mata Kuliah Kecerdasan Artifisial Terapan

Projek ini melibatkan:
1.M. Ramadhan Fathoni 
2.Davin Ahmad Alaudin
3.Vanisa Yunia Anggraini
4.R. Clara

🚀 Fitur Utama

Exploratory Data Analysis (EDA) untuk memahami pola ulasan.

Text Preprocessing (case folding, cleansing, tokenisasi, stopwords, stemming).

Manual Labeling untuk kategori sentimen:

positif

negatif

netral

Pembagian Dataset (train-test split).

Training Model SVM untuk klasifikasi sentimen.

Evaluasi Model menggunakan:

Accuracy

Confusion Matrix

Classification Repor

🧠 Algoritma dan Metodologi
1. Preprocessing

Menghapus karakter yang tidak diperlukan (URL, angka, simbol)

Case folding (lowercase)

Tokenisasi

Stopword removal

Stemming Bahasa Indonesia

2. Ekstraksi Fitur

Menggunakan TF-IDF Vectorizer agar teks bisa diolah oleh model ML.

3. Modeling

Model utama:

Support Vector Machine (SVM) - Linear Kernel

Alasan pemilihan:

SVM sangat baik untuk data teks berdimensi tinggi.

Performa kuat pada dataset berukuran kecil–menengah.

📈 Hasil Model

Ringkasan hasil evaluasi :

Akurasi: 90%+

Confusion Matrix: menunjukkan performa baik untuk sentimen positif dan negatif

Model stabil dan siap digunakan untuk klasifikasi ulasan baru.

🛠️ Teknologi yang Digunakan

Python

Scikit-learn

Pandas

NumPy

NLTK / Sastrawi

Matplotlib & Seaborn

