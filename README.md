# Web Prediksi Regresi Linear

Aplikasi web sederhana interaktif yang dibangun menggunakan **Streamlit** untuk memprediksi nilai (Performance Index) berdasarkan beberapa fitur input dari pengguna. Model prediksinya menggunakan algoritma **Regresi Linear Berganda** (Multiple Linear Regression) dan dilatih menggunakan Scikit-Learn.

Proyek ini dibuat untuk **PPKD Jakarta Selatan — Kejuruan Data Analyst**.

## Fitur Input

Aplikasi ini menerima 5 input dari pengguna untuk melakukan prediksi:
- **Hours Studied**: Jumlah jam belajar
- **Previous Scores**: Nilai ujian sebelumnya
- **Extracurricular Activities**: Keterlibatan dalam aktivitas ekstrakurikuler (1: Ya, 0: Tidak)
- **Sleep Hours**: Jumlah jam tidur
- **Sample Question Papers Practiced**: Jumlah contoh soal yang telah dikerjakan

## Prasyarat

Pastikan Anda memiliki Python yang telah terinstal di sistem Anda. Library utama yang digunakan dalam proyek ini adalah:
- `streamlit`
- `pandas`
- `numpy`
- `scikit-learn`
- `joblib`

Anda dapat melihat versi yang lebih spesifik pada file `requirements.txt`.

## Cara Menjalankan Aplikasi

1. Clone repositori ini atau download folder proyeknya.
2. Buka terminal atau command prompt, arahkan (*navigate*) ke dalam folder proyek ini.
3. Direkomendasikan untuk membuat *virtual environment* baru (opsional namun disarankan).
4. Install semua dependensi yang dibutuhkan dengan perintah:
   ```bash
   pip install -r requirements.txt
   ```
5. Setelah instalasi selesai, jalankan aplikasi web Streamlit dengan perintah berikut:
   ```bash
   streamlit run app.py
   ```
6. Aplikasi akan otomatis terbuka di browser Anda (secara default di `http://localhost:8501`).

## Struktur Proyek

- `app.py`: Kode utama aplikasi Streamlit (UI dan logika prediksi).
- `regresi_berganda.pkl`: Model Machine Learning (Linear Regression) yang sudah dilatih dan disimpan.
- `scaler.pkl`: Objek *StandardScaler* untuk melakukan standarisasi/normalisasi nilai input fitur numerik.
- `fitur.pkl`: List yang berisi urutan kolom/fitur yang digunakan.
- `requirements.txt`: Daftar library Python beserta versinya yang dibutuhkan untuk menjalankan aplikasi.

## Penggunaan

1. Buka aplikasi di browser.
2. Pada panel sebelah kiri (Sidebar), masukkan nilai untuk setiap fitur yang diminta.
3. Klik tombol **Prediksi**.
4. Aplikasi akan menampilkan hasil prediksi secara langsung di halaman utama.
5. Anda juga dapat melihat rincian input yang Anda masukkan serta nilai koefisien model untuk menjaga transparansi interpretasi regresi linear.
