# Proyek CNN untuk Klasifikasi Gambar — Dataset Fruit-360
1. Pendahuluan

Proyek ini bertujuan untuk membangun model Convolutional Neural Network (CNN) untuk melakukan klasifikasi gambar buah menggunakan dataset Fruit-360. Model dikembangkan berdasarkan standar praktik machine learning modern, serta mengikuti seluruh kriteria yang ditetapkan dalam tugas, termasuk pemilihan dataset, pembagian data, arsitektur model, visualisasi performa, dan penyimpanan model dalam berbagai format.

2. Deskripsi Dataset

Dataset yang digunakan adalah Fruit-360, sebuah dataset publik yang berisi gambar berbagai jenis buah dengan jumlah total lebih dari 70.000 gambar. Seluruh gambar memiliki ukuran seragam dan latar belakang yang bersih sehingga sesuai digunakan untuk tugas klasifikasi visual.

Dataset ini memenuhi seluruh persyaratan yaitu:

Memiliki lebih dari 1000 gambar.

Tidak termasuk dalam daftar dataset yang dilarang (seperti Rock–Paper–Scissors atau X-Ray).

Memiliki struktur folder yang mendukung pembagian data menjadi train, validation, dan test.

Dataset diperoleh menggunakan KaggleHub, yang mengunduh data langsung dari Kaggle.

3. Persiapan Data
3.1 Pembagian Dataset

Dataset dibagi menjadi tiga bagian utama:

Training Set
Digunakan untuk melatih model CNN. Sebagian besar data (sekitar 80% dari data training asli) dialokasikan ke bagian ini.

Validation Set
Digunakan untuk mengevaluasi performa model selama proses pelatihan dan memantau indikasi overfitting. Sekitar 20% dari data training digunakan sebagai validation set.

Test Set
Digunakan untuk menguji performa akhir model menggunakan data yang tidak pernah dilihat selama proses pelatihan.

3.2 Praproses dan Augmentasi Data

Beberapa tahap praproses dilakukan, seperti:

Normalisasi nilai piksel,

Mengubah ukuran gambar,

Augmentasi data berupa rotasi, flipping, zoom, dan perubahan kontras.

Tahapan ini dilakukan untuk memastikan model mampu mengenali pola visual dengan lebih baik serta mencegah overfitting.

4. Arsitektur Model

Model CNN dibangun menggunakan Keras Sequential dan terdiri dari beberapa komponen utama:

Lapisan Conv2D untuk mengekstraksi fitur visual dari gambar,

Lapisan MaxPooling2D untuk mengurangi dimensi dan mempertahankan fitur penting,

Lapisan Flatten untuk mengubah data menjadi bentuk vektor,

Beberapa lapisan Dense untuk proses klasifikasi,

Lapisan Output Softmax untuk menghasilkan probabilitas dari setiap kelas buah.

Optimisasi model dilakukan menggunakan algoritma Adam, sementara fungsi loss menggunakan Sparse Categorical Crossentropy yang sesuai untuk klasifikasi multi-kelas.

Model ini memenuhi persyaratan untuk menggunakan:

Model Sequential,

Lapisan Conv2D,

Lapisan Pooling.

5. Pelatihan dan Evaluasi Model
5.1 Proses Pelatihan

Model dilatih selama beberapa epoch hingga menghasilkan performa yang stabil. Selama pelatihan, nilai akurasi dan loss pada training dan validation terus dipantau.

5.2 Evaluasi Akhir

Setelah pelatihan selesai, model dievaluasi menggunakan test set.
Model memenuhi kriteria dengan mencapai akurasi minimal 85% pada training set dan testing set.

6. Visualisasi

Untuk memantau perkembangan model selama pelatihan, dilakukan visualisasi berupa:

Grafik akurasi antara training dan validation,

Grafik loss antara training dan validation.

Visualisasi ini membantu mengidentifikasi pola overfitting atau underfitting serta menilai efektivitas model dalam belajar.

7. Penyimpanan Model

Sesuai kriteria, model disimpan dalam tiga format berbeda agar dapat digunakan di berbagai platform:

SavedModel (TensorFlow)
Format model standar TensorFlow untuk deployment server atau cloud.

TensorFlow Lite (TFLite)
Format ringan yang dapat dijalankan pada perangkat mobile, IoT, atau microcontroller.

TensorFlow.js (TFJS)
Format yang dapat digunakan di aplikasi web menggunakan JavaScript.

Proses konversi dilakukan setelah model mencapai performa optimal.

8. Inference (Opsional)

Model dapat digunakan untuk memprediksi kelas buah pada gambar baru. Tahapan inference mencakup:

Memuat gambar,

Mengubah ukuran dan menormalisasi gambar,

Melakukan prediksi menggunakan model,

Mengambil label dengan probabilitas tertinggi.

9. Teknologi yang Digunakan

Python

TensorFlow dan Keras

KaggleHub

Matplotlib

TensorFlow Lite

TensorFlow.js

10. Kesimpulan

Model CNN yang dibangun pada proyek ini berhasil memenuhi seluruh kriteria yang ditetapkan dalam tugas.
Dengan akurasi di atas 85% dan dukungan konversi model ke berbagai format, model ini dapat digunakan pada berbagai platform mulai dari server hingga perangkat mobile dan aplikasi web.

Proyek ini menunjukkan bahwa CNN merupakan metode yang sangat efektif untuk tugas klasifikasi gambar, terutama ketika dataset memiliki struktur dan kualitas gambar yang baik seperti Fruit-360.
