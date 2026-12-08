# SIMUTEH: Analisis Citra Daun Teh (v0.8-cnn)

Portofolio Praktikum Computer Vision P1–P12
**Prima Pratama Putra · NIM 2330511022 · Kelas TI-7A · SEED = 1022** <br>
Repository: https://github.com/primappratama/simuteh-2330511022 · tag versi terakhir: **`v0.8-cnn`**

SIMUTEH membantu petugas sortir kelompok tani teh rakyat di Kabupaten Sukabumi menilai bercak daun teh dari foto telepon genggam. Keluarannya kelas mutu (sehat, ringan, berat), persen luas bercak, dan jumlah bercak. Keputusan akhir tetap di tangan petugas.

## Isi per pertemuan

| Pertemuan | Notebook | Modul dan hasil utama | Tag |
|---|---|---|---|
| P1–P4 | `B1_lingkungan` … `B5_praproses` | `praproses.py`, `hasil/param_praproses.json` | `v0.1-praproses` |
| P5 | `P5_tepi` | `utils_tepi.py`, keputusan pemakaian tepi | `v0.2-tepi` |
| P6 | `P6_morfologi` | `bercak.py`, `hasil/param_bercak.json` | `v0.3-morfologi` |
| P7 | `P7_Segmentasi_2330511022` | `segmentasi.py`, `utils_segmentasi.py`, `laporan/p7_progress_report.md`, `laporan/logbook.csv` | `v0.4-segmentasi` |
| P8 | UTS (laporan dan slide P5–P6) | – | – |
| P9 | `P9_Fitur_2330511022` | `fitur.py`, `hasil/p9_fitur.csv`, pilihan 6 fitur | `v0.5-fitur` |
| P10 | `P10_Geometri_2330511022` | `geometri.py`, `simulasi.py`, `hasil/param_geometri.json` | `v0.6-geometri` |
| P11 | `P11_Klasifikasi_2330511022` | `klasifikasi.py`, `hasil/model_svm_p11.joblib`, `hasil/pembagian_data.csv`, `hasil/pedoman_anotasi.md` | `v0.7-klasifikasi` |
| P12 | `P12_CNN_2330511022` | `hasil/p12_perbandingan.csv`, `hasil/p12_keputusan_pendekatan.csv` (model `model_tl_p12.keras` ada di `Kode_P12_2330511022.zip`) | `v0.8-cnn` |

Semua notebook P7–P12 sudah dijalankan dari awal tanpa galat, dan semua TUGAS serta Jawaban Analisis sudah terisi.

## Cara menjalankan

```bash
pip install -r requirements.txt
cd notebook
python -m jupyter nbconvert --to notebook --execute --inplace P7_Segmentasi_2330511022.ipynb   # atau buka di VS Code / Jupyter
```

- Notebook dijalankan dari folder `notebook/`. Sel pertama mengenali folder ini dan memakai folder repository sebagai folder kerja. Dataset 60 citra (`data/sintetis`) dan dataset tahap 2 (`data/tahap2`, 300 citra, SEED 1023) dibangkitkan ulang bila belum ada, sehingga tidak diunggah.
- Urutan P7 → P9 → P10 → P11 → P12. P12 memakai `hasil/pembagian_data.csv` dan fitur P11, dan memeriksa bahwa pembagiannya sama.
- P12 membutuhkan TensorFlow dan bobot ImageNet MobileNetV2 (`mobilenet_v2_weights_tf_dim_ordering_tf_kernels_1.0_128_no_top.h5`). Keras mengunduhnya otomatis ke `~/.keras/models/`. Bila jaringan memblokir unduhan, letakkan berkas itu di folder tersebut. Di CPU, P12 berjalan beberapa menit.
- **P1–P6 dijalankan dengan versi `v0.3-morfologi`.** Mulai P7, sel acuan dosen menulis ulang modul `src/` (praproses, bercak, dan lainnya) dengan versi acuan, sehingga notebook B1–B5, P5, dan P6 tidak lagi cocok dengan `src/` terbaru. Untuk menjalankan ulang P1–P6: `git checkout v0.3-morfologi`, atau pakai folder dari `Kode_P5-P6_2330511022.zip`.

## Penyesuaian terhadap notebook acuan (P7–P12)

Notebook P7–P12 dibangun dari notebook acuan dosen. Selain mengisi identitas, TUGAS, dan jawaban, perubahan yang saya buat:

1. **Folder kerja lokal:** bila notebook dibuka dari `notebook/` di dalam repository, folder repository dipakai sebagai `ROOT` (di Colab tetap `/content/simuteh-<NIM>`).
2. **Isi ZIP:** sel terakhir hanya mengemas `src/`, berkas `hasil/` yang dibuat pada sesi itu, dan bahan laporan teks, seperti folder kerja Colab. Gambar P1–P6, notebook, Word, PowerPoint, dan PDF tidak ikut.
3. **Perbaikan SEED (P7–P12):** acuan hanya mengganti SEED di `buat_dataset_sintetis.py` ketika dataset belum ada. Pada jalankan ulang, `bercak_asli()` (P7) membaca SEED bawaan 1234 dan menghasilkan bercak acuan yang salah (teh_041: 12 bercak, padahal 7). SEED sekarang selalu diganti sebelum dipakai.
4. **P10 Langkah 5.3:** `geometri.simpan_param({})` diganti `geometri.simpan_param(syarat_44)` agar syarat mutu penjajaran hasil TUGAS 4.4 benar-benar tersimpan.
5. **P12 Langkah 3.1:** `keras.Input((128, 128, 3))` ditambahkan pada `augmentasi`. Tanpa itu, di Keras 3.16 `clone_model(tl)` pada Langkah 5.1 gagal ("already been configured to use input shape (1, 128, 128, 3)").

## Ringkasan hasil

### P1–P6 (tag `v0.3-morfologi`)

- **Kanal terbaik:** R (rerata KB 7,26 pada kelas berat). Praproses adaptif menaikkan KB pada 40 dari 40 citra berbercak (+48,7% sampai +108,0% per kondisi).
- **Tepi (P5):** `canny_persentil` q = 98, sigma 2 memberi F1 0,993. Tepi tidak dipakai untuk luas bercak (IoU isi kontur 0,28–0,29), hanya sebagai pemeriksa mutu batas.
- **Morfologi (P6):** akurasi kelas 0,983 (59/60), galat persen bercak 0,229. Kesalahan tersisa teh_030 (bayangan).

### P7 Segmentasi

- Mask daun terbaik: Otsu kanal S + dirapikan, IoU rerata 0,995 (terburuk kontras rendah 0,988).
- Rangkaian P7 dibanding P6: akurasi kelas 0,967 → 0,983; galat persen bercak 0,260 → 0,222; galat jumlah bercak 0,233 → 0,133; IoU bercak 0,777 → 0,808.
- Watershed terbaik memakai jarak minimum 7. K-means pada HS gagal memisahkan bercak (IoU 0,002) karena hue nampan melingkar di 0/180.

### P9 Fitur

- Fitur dipilih dengan rasio Fisher terhadap kelas dan terhadap kondisi cahaya: `persen_bercak`, `jumlah_bercak`, `rerata_luas_bercak`, `persen_kuning`, `simpang_H`, `simpang_R` (sama dengan pilihan acuan).
- Warna rerata ditolak karena lebih dipengaruhi cahaya daripada kelas (misalnya `rerata_S`: F kelas 0,001 vs F kondisi 19,9).

### P10 Geometri

- `cari_nampan_v2` (Otsu V, cadangan Otsu S terbalik) menaikkan foto bayangan yang berhasil diluruskan dari 0 ke 11 dari 12 (galat sudut maksimum 3,40 px).
- Pola acuan menaikkan keberhasilan penjajaran ORB 0,60 → 0,95 dan SIFT 0,83 → 1,00.
- Syarat mutu penjajaran: inlier ≥ 10, rasio ≥ 0,5, sebaran inlier ≥ 15%, inlier di keempat kuadran. Tidak ada penjajaran gagal yang lolos (syarat bawaan meloloskan 11).

### P11 Klasifikasi

- SVM linear (C = 100) pada 6 fitur terpilih: F1 makro CV 0,992 ± 0,010. Data uji tahap 2 dan 60 citra P1–P10 keduanya 1,000.
- Pembagian per foto vs per daun (Langkah 2.3): semua fitur dengan KNN k = 1 turun 0,930 → 0,630, jadi pembagian per daun wajib.
- Memilih k dengan data uji melaporkan F1 1,000, padahal pada data baru 0,983 (TUGAS 2.3).

### P12 CNN dan transfer learning (pembagian data sama dengan P11)

| Model | F1 makro uji | F1 60 citra P1–P10 |
|---|---|---|
| SVM fitur rekayasa (P11) | **1,000** | **1,000** |
| MobileNetV2, kepala saja | 0,831 | 0,849 |
| MobileNetV2, fine-tuning 30 lapisan | 0,764 | 0,727 |
| CNN dari awal | 0,477 | 0,522 |
| CNN + augmentasi | 0,454 | 0,481 |

- Keputusan pendekatan: **SVM fitur rekayasa sebagai model utama**, MobileNetV2 sebagai pembanding. Alasannya: data sedikit, cukup dengan CPU, dan alasan keputusan bisa ditunjukkan (persen dan jumlah bercak). TL dicoba ulang setelah ada ratusan foto nyata per kelas.
- Hasil P12 bisa sedikit berbeda antar-runtime (pelatihan jaringan saraf tidak sepenuhnya deterministik).

## Reprodusibilitas

| Hal | Nilai |
|---|---|
| SEED dataset | 1022 (4 digit terakhir NIM); tahap 2: 1023 |
| Dataset | 60 citra 640 × 480 (20 per kelas, 5 kondisi cahaya) + 300 citra tahap 2 (100 per kelas) |
| Pembagian P11–P12 | 60/20/20 berstrata (latih 180, validasi 60, uji 60), `hasil/pembagian_data.csv` |
| Lingkungan uji | Python 3.13, OpenCV 5.0.0, NumPy 2.5.3, pandas 3.0.5, scikit-image 0.26.0, matplotlib 3.11.2, scikit-learn 1.9.1, TensorFlow 2.22.0 (Keras 3.16.0), CPU |

Angka waktu (ms, detik) bergantung pada perangkat.

## Keterbatasan

- Semua data sintetis dari satu generator: bercak berbentuk lingkaran, lima kondisi cahaya buatan, satu jenis nampan. Akurasi di sini tidak boleh diklaim sebagai akurasi di kebun.
- Belum ada foto nyata dan belum ada umpan balik mitra (progress report P7 dan logbook mencatat "belum ada").
- Data uji hanya 60 citra. Tanpa satu kesalahan pun, akurasi sebenarnya masih bisa sekitar 95%.

## Bagian yang belum selesai atau perlu dicatat

- Tidak ada TUGAS atau Jawaban Analisis yang kosong pada P7–P12.
- **Umpan balik mitra** (P7 progress report, logbook) belum ada karena belum ada sesi dengan petugas sortir.
- **Waktu anotasi P7.4** adalah perkiraan, bukan hasil stopwatch.
- **Rencana dataset foto nyata dan izin** (P11.14, P12.14) masih berupa rencana. Pemotretan dan izin tertulis kelompok tani belum dilakukan.

## Sumber kode dan bantuan AI

- **Notebook acuan dan modul `src/` P7–P12** berasal dari notebook praktikum dosen (Asriyanik, M.T.). Bagian yang saya tulis atau ubah adalah sel identitas, sel TUGAS, jawaban analisis, dan penyesuaian di atas.
- **Modul P1–P6** (`praproses.py`, `utils_tepi.py`, `bercak.py`) mengikuti kode awal praktikum, lalu saya kembangkan sesuai tugas.
- **Bobot terlatih:** MobileNetV2 ImageNet dari Keras Applications.
- **Bantuan AI:** saya memakai Claude (Anthropic) untuk membantu menulis kode TUGAS, menelusuri galat, dan menyusun draf jawaban analisis serta laporan. Semua angka dalam jawaban diambil dari keluaran notebook ini, dan kode serta jawabannya sudah saya baca dan pahami sebelum dikumpulkan.

## Etika dan privasi

Data mentah tidak diunggah. Repository ini publik untuk keperluan penilaian dan hanya berisi data sintetis. Foto lapangan nantinya hanya memuat daun dan nampan, dengan GPS dimatikan dan EXIF dibersihkan, serta dipakai setelah ada izin tertulis kelompok tani. Keputusan akhir mutu tetap di tangan petugas.

## Versi

- `v0.1-praproses`: akuisisi dan praproses (P1–P4)
- `v0.2-tepi`: deteksi tepi dan keputusan pemakaiannya (P5)
- `v0.3-morfologi`: operasi morfologi, komponen terhubung, dan modul `bercak.py` (P6)
- `v0.4-segmentasi`: segmentasi daun dan bercak, watershed, progress report (P7)
- `v0.5-fitur`: ekstraksi fitur dan pemilihan fitur (P9)
- `v0.6-geometri`: transformasi geometri, penjajaran, dan syarat mutu (P10)
- `v0.7-klasifikasi`: KNN dan SVM, model dan pedoman anotasi (P11)
- `v0.8-cnn`: CNN, transfer learning, dan keputusan pendekatan akhir (P12)
