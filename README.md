# SIMPRO (Sistem Image Processing)
**Copyright © Mengasah (2026)**

Aplikasi pengolahan citra digital (PCD) berbasis web yang komprehensif, dirancang untuk mempermudah eksperimen manipulasi citra dengan 56 operasi berbeda. Aplikasi ini memungkinkan pengguna untuk melihat hasil pengolahan secara langsung (real-time) lengkap dengan rumus matematis dan analisis histogram.

---

### 👥 Tim Pengembang (Mengasah)
- **Afdhal Fidi Ansori**
- **Muhammad Rifqi Fathurrahman**
- **Yusuf Budiawan Azri**

**Repository:** [GitHub SIMPRO](https://github.com/Menguncups/PCD-Image-Processing-App)

---

## 🚀 Fitur Utama

- **56 Operasi Citra**:
  - **Basic Ops**: Aritmatika (tambah, kurang, kali, bagi), Operasi Boolean, Negatif, dan Thresholding.
  - **Geometrics**: Translasi, Rotasi, Zooming, Flipping, dan Cropping.
  - **Enhancement**: Perbaikan kualitas citra melalui pengaturan Brightness, Contrast, Histogram Equalization, serta Smoothing & Sharpening (Spatial & Frequency Domain).
  - **Noise**: Simulasi berbagai jenis noise seperti Gaussian, Rayleigh, Erlang, Exponential, Uniform, dan Impulse.
  - **Edge Detection**: Deteksi tepi menggunakan metode Sobel, Prewitt, Robert, Laplacian, Canny, hingga Compass.
  - **Segmentation**: Pemisahan objek menggunakan Otsu (Global & Multi-level), Adaptive Thresholding, dan pencarian kontur.
- **Visualisasi Rumus**: Menampilkan rumus KaTeX pada setiap parameter operasi untuk tujuan edukasi.
- **Analisis Histogram**: Grafik perbandingan distribusi intensitas warna antara citra asli dan hasil secara berdampingan.
- **Manajemen Sesi**: Keadaan ruang kerja tetap utuh meskipun halaman dimuat ulang berkat penyimpanan berbasis folder sesi.

---

## 🛠️ Persyaratan Sistem

Pastikan Anda memiliki Python 3.9+ terinstal. Aplikasi ini bergantung pada pustaka berikut:
- **Flask**: Web framework untuk antarmuka pengguna.
- **OpenCV & NumPy**: Mesin utama pemrosesan citra dan matriks.
- **SciPy**: Digunakan untuk perhitungan frekuensi dan operasi matematis tingkat lanjut.

---

## 💻 Cara Menjalankan

1. **Persiapan Lingkungan**:
   Disarankan menggunakan virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Linux/macOS
   # atau
   .\venv\Scripts\activate   # Windows
   ```

2. **Instalasi Library**:
   ```bash
   pip install -r requirements.txt
   ```

3. **Menjalankan Server**:
   ```bash
   python app.py
   ```
   Secara default, aplikasi akan berjalan di `http://127.0.0.1:5000`.

---

## 📂 Struktur Folder

- `app.py`: Skrip utama untuk menjalankan server Flask.
- `data/`: Berisi `menu.json` yang mengatur struktur menu sidebar secara dinamis.
- `pcd/`:
  - `core/`: Implementasi algoritma pemrosesan citra.
  - `utils/`: Fungsi pembantu untuk manajemen gambar dan file.
  - `workspace.py`: Logika manajemen sesi, riwayat (undo), dan penyimpanan sementara.
- `web/`:
  - `routes_*.py`: Definisi endpoint API dan halaman web.
  - `static/`: Aset frontend seperti JavaScript (Core, UI, Actions), CSS, dan gambar.
  - `templates/`: File HTML Jinja2 untuk struktur antarmuka.
- `instance/`: Berisi data sementara sesi pengguna (citra yang diunggah dan hasil olah).

---

## 📝 Catatan Penggunaan
- **Citra B**: Hanya muncul secara otomatis jika operasi yang dipilih membutuhkan dua input (seperti operasi aritmatika).
- **Geometric Ops**: Karena memerlukan perhitungan intensif, operasi ini hanya berjalan saat tombol "Jalankan" ditekan (tidak otomatis/live).
- **Batas Ukuran**: Mendukung unggahan hingga 20MB atau resolusi tinggi (maks 40 Megapiksel).
