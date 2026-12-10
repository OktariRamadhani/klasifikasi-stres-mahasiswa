Klasifikasi Tingkat Stres Mahasiswa Menggunakan Decision Tree

Projek mandiri mata kuliah Data Mining (Sistem Komputer, Universitas Sriwijaya). Membangun dan mengevaluasi model Decision Tree untuk memprediksi tingkat stres mahasiswa (skala 1-5) dari lima faktor survei.

Tujuan

Mengklasifikasikan tingkat stres mahasiswa berdasarkan:

Kualitas tidur
Frekuensi sakit kepala per minggu
Performa akademik
Beban belajar
Frekuensi aktivitas ekstrakurikuler per minggu
Dataset
Nama: Student Stress Factors (isi sumber dan link dataset di sini, misalnya Kaggle)
Ukuran awal: 520 baris, 6 kolom (5 fitur + 1 target)
Setelah menghapus duplikat: 104 baris unik
Target: tingkat stres (1-5), 5 kelas dengan distribusi relatif seimbang
Tools

Python, Google Colab, Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn

Alur Pengerjaan
Membaca dan memahami data (ukuran, tipe data, statistik, data kosong, duplikat)
Menghapus 416 baris duplikat sebelum pembagian data untuk mencegah data leakage
Memisahkan fitur dan target
Membagi data training dan testing (80:20, stratified)
Membangun model Decision Tree (criterion='gini')
Evaluasi: accuracy, precision, recall, F1-score, dan confusion matrix
Membandingkan akurasi training dan testing untuk mendeteksi overfitting
Hasil
Metrik	Nilai
Akurasi training	95,18%
Akurasi testing	38,10%
Kedalaman pohon	14
Jumlah daun	53

Detail per kelas ada di classification report dan confusion matrix di dalam notebook.

Analisis
Selisih akurasi training dan testing yang besar menunjukkan model mengalami overfitting: pohon tumbuh sangat dalam (depth 14, 53 daun) untuk hanya 83 data training, sehingga model menghafal data latih.
Data testing hanya 21 baris, sehingga hasil evaluasi sangat sensitif terhadap satu prediksi saja.
Dengan 5 kelas, tebakan acak sekitar 20%, jadi 38,10% masih di atas acak tetapi belum memuaskan.
Fitur survei yang terbatas (5 fitur) dan data yang sedikit membuat pembedaan 5 level stres secara halus menjadi sulit.
Rencana Pengembangan
Membatasi kompleksitas pohon (max_depth, min_samples_leaf, min_samples_split)
Memakai Stratified K-Fold Cross-Validation agar evaluasi lebih stabil
Hyperparameter tuning dengan GridSearchCV
Membandingkan dengan model lain (Random Forest, Logistic Regression) dan baseline
Menganalisis feature importance
Mencoba menyederhanakan target menjadi 3 kelas (rendah, sedang, tinggi)
Menambah jumlah data
Cara Menjalankan
Buka file Project_Final_Data_Mining_Oktari.ipynb di Google Colab
Unggah dataset CSV saat diminta pada bagian "Membaca Dataset"
Jalankan semua sel secara berurutan (Runtime > Run all)
Struktur Repository
.
├── Project_Final_Data_Mining_Oktari.ipynb
├── README.md
└── (dataset CSV, jika lisensi dataset mengizinkan)
Penulis

Oktari Ramadhani Mahasiswa Sistem Komputer, Universitas Sriwijaya (angkatan 2025) Email: ramadhanioktari38@gmail.com
